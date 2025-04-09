Resources:
* https://maker.pro/raspberry-pi/tutorial/grid-detection-with-opencv-on-raspberry-pi (How to separate the grid)
* https://pyimagesearch.com/2020/08/10/opencv-sudoku-solver-and-ocr/ (info about ocr process - ignoring cell if < 3% filled)
* https://medium.com/hackernoon/sudoku-solver-w-golang-opencv-3-2-3972ed3baae2 (talks about newspaper puzzles)


Ideas:
* Dilate image to increase thickness of lines


Algorithm (idea):
* Extract grid: gray, blur, threshold, largest contour, warp perspective
* Extract cells: gray, threshold, dilate/erode?, canny?, contours, filter for size (base on % of image?)...
* Extract digit: gray, blur?, threshold, contours, sort by center of mass (sort by y, chunk, sort by x, merge), ignore if area filled < 3 % (should be an empty cell), ocr
* Check for solution
* Also check that 81 cells was found