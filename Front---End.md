## Front End

ChoCryption helps users embed hidden messages in images using a cryptography technique known as ** stenography **.  

Upon navigating to ChoCrypt, users are brought to the home page, 'Encrypt', where they can submit their secret message by typing into the input box that says 'your message*.   

** Encrypt and Encode ** 

The message is run through an encoding process that uses a stenography module to embed that message inside an image provided by our website.  When the process completes, the page will show a photo that actually contains the user's secret message!  Now the user can copy the message send it to a friend, and tell them to decode it on ChoCrypt.

In order to use the stenography module, the message is passed to 'encodeRouter.js' and 'encodeController.js' via our server, 'server.js'.  'EncodeRouter.js' and 'encodeController.js' then invokes the 'Encode' method defined in 'messageProcessing.js', passing in the message supplied to the client.  Currently, the 'Encode' function is set up with arguments to take the name of the image on the server that we wish to use to hide the message.  For this first MVP, we simply use an image called 'Cho' in the 'temp' folder every time, but some light refactoring should allow functionality to choose the  image used.  I leave it to the next team to decide what exactly they want to do with this flexibility...
Study the website architecture diagram on this wiki to see the server 'path' from the client to 'messageProcessing.js'.

'EncodeController.Encode' has many checks to make sure that the image specified as the 'imageFile' to 'embed into' is in fact, an image.  It will try to coerce other image formats to the .png type.  If successful, there will be a .png file in the 'encoded' folder with the embedded message.

** Decrypt and Decode ** 

To extract the message in an image, simply upload it to the 'Decrypt' page, where it is passed through a decoding process. If the image uploaded contained a hidden message, the page should display it back to the user.

When an image is uploaded, the file is first saved to the same temp folder used in the 'encrypt and encode' process, via 'imageRouter.js' and 'imageController.js'.  

Then, the path of the uploaded image is passed to 'decodeRouter.js' and 'decodeController.js' via the server.  Again, 'messageProcessing.js' checks to make sure the file is the correct format, throwing error messages if necessary.  If the format is correct, 'messageProcessing.Decode' will call the appropriate function in 'steg.js' to extract the embedded message, displaying it to the screen. 