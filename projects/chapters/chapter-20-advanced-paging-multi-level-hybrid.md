# Chapter 20: Advanced Paging (Multi-level, hybrid)

## Varying Page sizes

Increasing a page by a factor of X decreases the size of a page table by a factor of 4!

## Use Paging and Segments

Remember that Semgments use base registers and limits, base used to show where in physical addresss the segment is, and limits to show how big that segment is.

We can segment the process into 3 parts, code, stack, and heap.

Each segment has base register and limits.

The limit represent the max number of pages now though. And the base register represents where a page table is for that particular segment.

SO a VA looks like:

				[Seg | VPN | Offest]
        
        
 ### Issues
 
 Hybrid approach still has the issue that seg brings, it's not flexible and forces us to pattern the address space in a specific way, leading to wasting memory with a page table if a heap segment is seldom used.
 
Also, it leads to extern frags, page tables can be a varied number amount now.

## Multi-Level PT

Not just having a PT Base Reg now, we also have a PD Base Reg.

Think of this as an matrix. The row is the Page Directory's entry. More specifically, a page directory's entry holds the address pointing to the very first element of that specific row. 

A specific element in this matrix represents a page table entry, thus representing a frame.

So essentially, we can access a specific frame by choosing a specific row or page directory entry, and a specific column or an offset for that specific row.

				VA: [Page Directory Index | Page Table Index | Offset for specific page/frame ]

### Page Directory Entry

PDE entry has:
- valid bit
	- at least one page uses that page frame
- page frame number
  - tells us where a page table is
  
PTE entry still has:
 - valid bit
 - protection bit
 - Page Frame Nubmer
   - Tells us where the location of the frame in which the page is stored in.
   
## More than 2 levels

You can determine if you need more than 2 levels easily. You just have to keep adding a new level until your Page Directory Table fits in one page size.

e.g. if the Page Directory Index bits is 14 bits but a page can only hold 512/4 = 128 entries, you can say well let's have two page dirs, each using 7. So now you have 2^7 = 128 entries for each page directory. 512 represtns a page size in bytes. 4 represents size of Page Dir entry.
