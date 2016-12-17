# Pintos Filesys

## Intro

For Filesys, we were required to implement sub directories and files beyond the root level. Currently, pintos only supports reading and creating files from root level directory, the only directory right now. We have to add the ability to add new directories and sub directories and sub files. 

Lastly, we are required to implement growth for these files/directories. Writing past the EOF should not return an error or 0 anymore, it should instead grow the file so that the writing can fit. Only when there is no file disk memory left, a writing past EOF should return error. 

## A scenario

I'm gonna give an example before going into more details just to give more clarity.
An example would be say I create a new file 0 bytes. 

Suppose that in this pintos fs_device layout:
There are no directories except for root.
The fs_device memory block is a total of 15 sectors large.
The top row is the actual data type. The bottom row is the sector number.



|  BITMAP_INODE| ROOT_DIR_INODE  | A |  |  |  |  |  |   |   |   |   |   |   |   |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|  0 | 1 | 2  | 3  |4   | 5  | 6  | 7  | 8  | 9  | 10  |11   |12   |13   | 14  |

