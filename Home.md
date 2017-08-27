Roadmap:
1) suduko_solver.py which is python script to solve for a sudoku puzzle.
2) opencv.py will take screenshot of puzzle ('sudoku.png') and make it more clearer and save it as 'output.png'
3) slice.py will slice image 'output.png' into 9x9 pieces naming then 'slice_img_(1-9)_(1-9).png' which is basically each block of sudoku (it is still a .png)
4) ocr.py will take each of those block 'slice_img_(1-9)_(1-9).png' and recognize each of these images inform of array, if it recognises a NULL then array[i] will be marked as '0' in that place else array[i] = result (which has been recognized)
5) we will use that array which we created and which has all the values after ocr and throw them into suduko_solver.py to get the solution.

#Problem :/ OCR is not working for slice_img_(1-9)_(1-9).png but when i used some other image 'captcha.png' ocr.py can recognise that captcha XD ... anyone willing please HELP WITH OCR 
