Resources:
* https://maker.pro/raspberry-pi/tutorial/grid-detection-with-opencv-on-raspberry-pi (How to separate the grid)
* https://pyimagesearch.com/2020/08/10/opencv-sudoku-solver-and-ocr/ (info about ocr process - ignoring cell if < 3% filled)
* https://medium.com/hackernoon/sudoku-solver-w-golang-opencv-3-2-3972ed3baae2 (talks about newspaper puzzles)
* https://github.com/darkeclipz/sudokai (Hough lines for segmenting the puzzle)
* https://stackoverflow.com/questions/9413216/simple-digit-recognition-ocr-in-opencv-python (Alternative to tesseract for OCR in opencv?) 
* https://blog.scottlogic.com/2020/01/03/webassembly-sudoku-solver.html (using ROI to apply changes only to cells)
* https://opencvpython.blogspot.com/2012/06/some-common-questions.html (general cv stuff)
* https://stackoverflow.com/questions/10196198/how-to-remove-convexity-defects-in-a-sudoku-square (Fixing warped grids)

Test data:
* https://www.kaggle.com/datasets/mexwell/sudoku-image-dataset
* https://github.com/wichtounet/sudoku_dataset

Ideas:
* Dilate image to increase thickness of lines
* Gamma correction??? (See comment for https://stackoverflow.com/questions/10196198/how-to-remove-convexity-defects-in-a-sudoku-square)
   * https://www.emgu.com/wiki/files/4.5.1/document/html/8e9fe7a4-4e67-3818-ecdf-27e3673c198a.htm (gamma correction in emgu.cv)
* cv2.RETR_EXTERNAL: Retrieves only the extreme outer contours
* [Increasing contrast](Increasing-Contrast) (see gemini AI)
* [Segmenting Cells](Segmenting-the-Cells) (see gemini AI)

Algorithm (idea):
* Extract grid: gray, blur, threshold, largest contour, warp perspective
* Extract cells: gray, threshold, dilate/erode?, canny?, contours, filter for size (base on % of image?)...
   * Option 1: find squares using contours
   * Option 2: Just cut into 9 x 9 squares based on image size
   * Option 3: Line seqmentation using hough transform and finding intersections
* Extract digit: gray, blur?, threshold, contours, sort by center of mass (sort by y, chunk, sort by x, merge), ignore if area filled < 3 % (should be an empty cell), ocr
* Check for solution
* Also check that 81 cells was found