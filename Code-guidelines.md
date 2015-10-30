### Folder paths

Should match the links followed to arrive at a page  
For example, to reach the film fest page you click on student activities, then click on film fest; So the folder path is /student-activities/film-fest/

##Commit Messages

When making a commit, the commit message should be brief but informative. Github recommends less than 50 characters, any more than ~~80~~ (actually slightly less, say 65) and the message will be cut off. If more information is neccesary, running `git commit` without `-m` will open a text editor where the first line is the main message, and all subsequent lines are the extended description.  

For example:  
`Completed minor fixes for issue #42. Re-factored files for fees and transit to their own folder in response to issue #52.` is too long. (on a side note, this should have been two commits, one for #42 and one for #52)  

On the other hand:  
`Fixed issue #29` is too short; It doesn't say what was actually changed.  

`Updated registration guide, issue #20` is an example of a good commit message, both referencing the issue and giving a brief description of what actually happened.

##Line length / Inline tags

Please limit line length to 80 characters where possible, and only use inline tags on single lines  
See [[here|Line length example]] for some explanation and examples  

##Copyright

When you drastically change a file, you can (and should) add your name to the copyright header of that file  
Please use tabs instead of spaces for indenting  
All code should be optimized for readability  

##Questions

If you have any questions, feel free to post an issue with the 'question' label