Using the original cscope_maps.vim file in Vim 8 would cause the following error when opening files:
`E568: duplicate cscope database not added`

This is commonly solved by the recommendation of adding `set nocscopeverbose` in your .vimrc or at the top of this file. The error is caused by /most/ distributions using a Vim version compiled with cscope support. As such Vim will attempt to load a cscope.out file (if it can find one) and will then cause the cscope_maps.vim file to throw the above error and fail to load. The updated cscope_maps.vim file in this repository removes the cscope file load, and relies on Vim to load the file, or optionally can be loaded by setting the `CSCOPE_DB` environment variable. 

NOTE: You will still get the above error if you set the path in `CSCOPE_DB` to the path of the file Vim chose to load. 
