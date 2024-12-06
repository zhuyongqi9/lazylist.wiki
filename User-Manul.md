*In fact, Lazylist is simple enough, you dont't need to read this user manul*

## How to run lazylist

`./lazylist`

## Baisc Useage

when you open lazylist, you will get a home page like this, you can use Arrow keys to select different component

<img width="1143" alt="截屏2024-12-06 14 25 15" src="https://github.com/user-attachments/assets/81f74b8f-3bd9-4afc-983b-0d9a26bed12f">

## Search Bar
<img width="740" alt="截屏2024-12-06 14 34 52" src="https://github.com/user-attachments/assets/671d92bf-3d83-46d4-9bc4-d023a2b53f07">

The Top of search Bar is current path, you can type [Esc] to enter into parent directory

Then is Target File, you may have noticed two search conditions: 
- “Aa” indicates case-insensitive search
- “.*” allows the use of regular expressions.

On the right side of the targetfile field, there’s a filter button. Clicking it opens a file filtering option, which currently only supports filtering by file size. If you need additional filters, please leave a comment in the issue tracker.


## File View
<img width="737" alt="image" src="https://github.com/user-attachments/assets/b78782f3-b0fe-462a-b850-894dd48efc17">

use arrow keys to selected file

if you want to enter into directory, just type [Enter], type[Esc] will go back to parent path
if you want to operate file, type[x], then you will see a dialog

Click the "size" will sort file ascending，click again will sort file descending

Click "Last Modified Time" can choose whether to show file created time of last modified time


<img width="273" alt="image" src="https://github.com/user-attachments/assets/2af8dade-4419-4ff5-98ec-063342dcbe08">

## BookMark
You can use arrow keys to select bookmark, type [Enter] will show file of bookmark
<img width="1119" alt="image" src="https://github.com/user-attachments/assets/109dc649-e675-4032-ab60-eb5415d8d213">


## Recycle Bin
Lazylist provides a trash-like mechanism where deleting a file doesn’t immediately remove it but instead moves it to a trash bin. you can set Recycle Bin Path at config Page

In the trash bin, you can use the arrow keys to navigate through the trashed files. 

Pressing x will bring up a dialog allowing you to either restore the file or permanently delete it from the disk.

<img width="960" alt="截屏2024-12-06 14 51 31" src="https://github.com/user-attachments/assets/e50527cd-ba22-40a8-b4ad-5313aa91c3a6">

