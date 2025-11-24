# Linux Kernel Bug Analysis: Hugetlb Unmap Alignment Issue

## Bug Report Summary

**Trigger**: blktests nvme/029  
**Kernel Version**: 6.18.0-rc5  
**Crash Location**: `mm/hugetlb.c:5868` - `BUG_ON(start & ~huge_page_mask(h))`  

## Root Cause Analysis

### The Problem

The kernel crashes with `BUG_ON` in `__unmap_hugepage_range()` when trying to unmap hugetlb pages during process exit. The BUG_ON checks enforce that start and end addresses must be aligned to huge page boundaries:

```c
BUG_ON(start & ~huge_page_mask(h));
BUG_ON(end & ~huge_page_mask(h));
```

### The Bug

In `mm/memory.c:unmap_single_vma()`, when handling hugetlb VMAs, the code calculates start and end addresses using:

```c
unsigned long start = max(vma->vm_start, start_addr);
unsigned long end = min(vma->vm_end, end_addr);
```

Then directly calls:

```c
__unmap_hugepage_range(tlb, vma, start, end, NULL, zap_flags);
```

**The issue**: Even if `start_addr` and `end_addr` are properly aligned (e.g., by `hugetlb_zap_begin()` calling `adjust_range_if_pmd_sharing_possible()`), the `max()` and `min()` operations can produce unaligned results if `vma->vm_start` or `vma->vm_end` are not aligned to huge page boundaries.

### Call Stack from Bug Report

```
exit_mmap+0xf0/0x3b0
  -> __mmput+0x3e/0x140
    -> exit_mm+0xaf/0x110
      -> do_exit+0x1ad/0x450
        -> do_group_exit+0x30/0x80
          -> __x64_sys_exit_group+0x18/0x20
```

The nvme command process is exiting, and during cleanup of its memory mappings, the unaligned addresses trigger the BUG_ON.

### Reproducer Explanation

The nvme write command:
```bash
nvme write --start-block=511 --block-count=1023 --data-size=524288 \
  --data=/tmp/blk_img_4aWO9O /dev/nvme0n1
```

This command:
1. Opens and reads the temporary file (likely using mmap)
2. The read operation may use transparent huge pages or hugetlb for efficiency
3. When the nvme command exits, it triggers the memory unmapping
4. If VMA boundaries aren't aligned to huge page boundaries, the bug triggers

The "Bad address" (EFAULT) error happens because the memory is being unmapped incorrectly, causing subsequent operations to fail.

## The Fix

### Location
`mm/memory.c:unmap_single_vma()`

### Solution
Before calling `__unmap_hugepage_range()`, ensure start and end addresses are properly aligned to huge page boundaries:

```c
struct hstate *h = hstate_vma(vma);
unsigned long hpage_size = huge_page_size(h);

/*
 * Ensure start and end are aligned to huge page boundaries.
 * The max/min operations above may produce unaligned addresses
 * if vma boundaries are not aligned to huge page size.
 * __unmap_hugepage_range() requires proper alignment (enforced
 * by BUG_ON checks).
 *
 * Round start down and end up to include all huge pages that
 * overlap with the [start, end) range.
 */
start = ALIGN_DOWN(start, hpage_size);
end = ALIGN(end, hpage_size);

__unmap_hugepage_range(tlb, vma, start, end, NULL, zap_flags);
```

### Why This Works

1. **ALIGN_DOWN(start, hpage_size)**: Rounds start address down to the nearest huge page boundary, ensuring we don't miss any huge page that overlaps with the original range.

2. **ALIGN(end, hpage_size)**: Rounds end address up to the nearest huge page boundary, ensuring complete coverage of all huge pages in the range.

3. This approach is safe because:
   - We're unmapping during process exit or VMA teardown
   - Unmapping extra aligned regions doesn't cause issues as we're cleaning up
   - The alignment ensures __unmap_hugepage_range() can properly iterate over huge pages

### Why Other Callers Don't Have This Issue

Looking at `mm/hugetlb.c:unmap_hugepage_range()` (another caller of `__unmap_hugepage_range()`), it already handles alignment via `adjust_range_if_pmd_sharing_possible()` for PMD sharing. However, that only ensures PUD alignment, not necessarily huge page alignment. The key difference is that `unmap_hugepage_range()` is called with addresses that are already expected to be aligned, while `unmap_single_vma()` can receive arbitrary VMA boundaries.

## Testing

To test this fix:
1. Run blktests nvme/029
2. Verify no kernel panic occurs
3. Check that nvme write operations complete successfully
4. Monitor dmesg for any hugetlb-related warnings

## Impact

This fix prevents kernel panics when processes using hugetlb pages (either explicitly or via transparent huge pages) exit with VMAs that have unaligned boundaries. This is particularly important for I/O operations that may use large pages for performance.

