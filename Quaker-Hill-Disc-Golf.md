- This simple app aims to solve the problem of having to manually add scores on a disc golf score sheet.
- Take a picture, and let the app recognize the digits and add the scores up.
- We are initially planning to tailor it to our favorite Disc Golf course, Quaker Hill Disc Golf 

# How it will work

- Take a picture, the image gets passed to CoreImage, which converts to grayscale, applies an adaptive threshold to extract digits, then passes it in through a CNN to recognize each digit

- The digits belonging to the same row, that is, same y-coordinate or thereabouts are summed up to give the score