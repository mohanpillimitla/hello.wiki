## Loading the model :
### This is after only once you have build the model and train it.since i have already trained the model so i got these files model.json and 
model.h5

**The accuracy of my model is 73.7% with train data and 72% with validation data**

**model.json is the json format of our model and model.h5 are the weights we got after training our model**

you can find the building and training of model in https://github.com/mohanpillimitla/hello/blob/master/uploadimage/model.ipynb

you can train the model the by opening the model.ipynb in google collab by clicking the link open in collab present above the notebook in github


1.we have model.json file which will have the model stored in json format.

2.how we obtain the model.json??:)
  2.1.simple !!!  after defining the model we can convert that model into json using functions which are present out of the box  and use whenever we want.I will explain this in the other page

3.how to load the model from disk and use??
  3.1`from keras.models import model_from_json` This function will load the model from json which is present in the disk
      ` loaded_model = model_from_json(loaded_model_json) 
  3.2 **loaded_model_json** is output of file.read()

4.how to load weights from disk to our model??
  4.1` loaded_model.load_weights("./uploadimage/model.h5")`

5.This means we can use the learning of our model for prediction

6.continued in [nextpage](https://github.com/mohanpillimitla/hello/wiki/Integration-of-the-app-with-tensorflow-prediction-model)


