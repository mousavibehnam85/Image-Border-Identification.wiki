Welcome to the Image-Border-Identification wiki!

# The images sudden change of color has been used for identification of the image borders an contours



     import cv2
     import numpy as np

     # Load the complete image
     image_path = 'Woman_at_Beach.png'  # Replace with the actual path
     image = cv2.imread(image_path)


     # Convert the image to grayscale
     gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)

     # Apply GaussianBlur to reduce noise and improve contour detection
     blurred = cv2.GaussianBlur(gray, (5, 5), 0)

     # Use Canny edge detection to find edges in the image
     edges = cv2.Canny(blurred, 30, 150)

     # Find contours in the image
     # we ignore the heirarchy info by "_"
     contours, _ = cv2.findContours(edges, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)

     # Create a mask for the object(s) detected by contours
     # -1: This parameter indicates that all contours in the contours list should be drawn.
     # thickness=cv2.FILLED: This parameter specifies the thickness of the contour lines
     mask = np.zeros_like(gray)
     # mask in the context of cv2.drawContours is to create a binary image that represents the filled areas enclosed by the contours

     cv2.drawContours(mask, contours, -1, (255), thickness=cv2.FILLED)

<img width="1012" alt="Screen Shot 2024-02-06 at 2 33 37 PM" src="https://github.com/mousavibehnam85/Image-Border-Identification/assets/154640858/39bdbbd0-f519-4cb7-8737-c37196224769">


# Apply the mask to the original image
     segmented_image = cv2.bitwise_and(image, image, mask=mask)

     # Display the results
     cv2.imshow('Original Image', image)
     cv2.imshow('Segmented Image', segmented_image)

     cv2.waitKey(0)
     cv2.destroyAllWindows() # you will need to restart the Kernel

<img width="1014" alt="Screen Shot 2024-02-06 at 2 34 37 PM" src="https://github.com/mousavibehnam85/Image-Border-Identification/assets/154640858/900d256d-0bb5-42a6-9ffe-958b835dc5b7">

