### prediction

After the file is uploaded it will call the predict method the predict method will intialize the model and load the weights as explained above

2.` loaded_model = load_model_and_pretrained_weights()` -->initialize model and load weights
    `result = loaded_model.predict(test_image)` will return the class(floral,printed,stripes,plain)