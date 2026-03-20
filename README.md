# CV-Practical_2_48
img1= imread("apple.jpg");
figure,imshow(img1);
title('original');
gray1=rgb2gray(img1);
colored1=ind2rgb(gray1,jet(256));
figure, imshow(colored1);
title('coloered image');
