# Ex05 Image Carousel
## Date:22-12-26

## AIM
To create a Image Carousel using React 

## ALGORITHM
### STEP 1 Initial Setup:
Input: A list of images to display in the carousel.

Output: A component displaying the images with navigation controls (e.g., next/previous buttons).

### Step 2 State Management:
Use a state variable (currentIndex) to track the index of the current image displayed.

The carousel starts with the first image, so initialize currentIndex to 0.

### Step 3 Navigation Controls:
Next Image: When the "Next" button is clicked, increment currentIndex.

If currentIndex is at the end of the image list (last image), loop back to the first image using modulo:
currentIndex = (currentIndex + 1) % images.length;

Previous Image: When the "Previous" button is clicked, decrement currentIndex.

If currentIndex is at the beginning (first image), loop back to the last image:
currentIndex = (currentIndex - 1 + images.length) % images.length;

### Step 4 Displaying the Image:
The currentIndex determines which image is displayed.

Using the currentIndex, display the corresponding image from the images list.

### Step 5 Auto-Rotation:
Set an interval to automatically change the image after a set amount of time (e.g., 3 seconds).

Use setInterval to call the nextImage() function at regular intervals.

Clean up the interval when the component unmounts using clearInterval to prevent memory leaks.

## PROGRAM
```

import React, { useState, useEffect } from "react";

function App() {
  const images = [
    "https://picsum.photos/id/1015/600/300",
    "https://picsum.photos/id/1018/600/300",
    "https://picsum.photos/id/1025/600/300",
    "https://picsum.photos/id/1035/600/300"
  ];

  const [currentIndex, setCurrentIndex] = useState(0);

  // Next Image
  const nextImage = () => {
    setCurrentIndex((prevIndex) =>
      (prevIndex + 1) % images.length
    );
  };

  // Previous Image
  const previousImage = () => {
    setCurrentIndex((prevIndex) =>
      (prevIndex - 1 + images.length) % images.length
    );
  };

  // Automatic Image Rotation
  useEffect(() => {
    const interval = setInterval(() => {
      nextImage();
    }, 3000);

    return () => clearInterval(interval);
  }, []);

  return (
    <div style={{ textAlign: "center", padding: "30px" }}>
      <h1>Image Carousel</h1>

      <img
        src={images[currentIndex]}
        alt="Carousel"
        width="600"
        height="300"
        style={{ objectFit: "cover" }}
      />

      <br /><br />

      <button onClick={previousImage}>
        Previous
      </button>

      {" "}

      <button onClick={nextImage}>
        Next
      </button>

      <h3>
        Image {currentIndex + 1} of {images.length}
      </h3>
    </div>
  );
}

export default App;
```

## OUTPUT
<img width="1850" height="972" alt="image" src="https://github.com/user-attachments/assets/1073061b-2b5f-4aa4-95b5-5e4ceee59978" />


## RESULT
The program for creating Image Carousel using React is executed successfully.
