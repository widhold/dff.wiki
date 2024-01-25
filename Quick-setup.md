Install:

Pull the code, and install the needed libraries:

* numpy
* cv2 => install opencv-python
* skimage => install scikit-image
* timeit
* multiprocessing
* time
* os
* random

Than set the filepaths for the start picture:

    img = cv2.imread('./start.jpg') # path to start picture
    img_follow = cv2.imread('./start.jpg') # path to start picture, so follow is not empty

...and the path of the following pictures:

    with os.scandir('./media/') as it: #path to the pictures

Now you can start the program, and it will go through all pictures in the media folder. You may make a screen capture video, and play it 400% the speed it is recorded, to have a decent viewing speed.



