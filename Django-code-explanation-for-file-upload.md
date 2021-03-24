### DRF Code

1.we have created a serializer which will act like a form

  `  class UploadSerializer(Serializer):`
        `file_uploaded = FileField()`
        `class Meta:`
           `fields = ['file_uploaded']`

file_uploaded is the field and FileField() is the field type.It will create a form with file upload field on the fly.Here we are not using any models because we dont need to keep track of the file once it is predicted.
If we want to keep track of these files then we should add a model and also in views we should use model viewset.





2.In views.py we will use this serializer and specify this serializer class as below
     ` class UploadViewSet(ViewSet):`
          `serializer_class = UploadSerializer`




3.Here we are using viewsets and routers so that we dont need to explicitly bind the urls to http methods.The routers will automatically take care of this



4.The complexity of writing regex for handling the urls will be taken care by routers.



5.whenever a Post method is made at the url localhost:8000/upload the view will respond and will trigger the create method
     `  def create(self, request):`
        `file_uploaded = request.FILES.get('file_uploaded')`
        `if file_uploaded: `
            `return Response(predict(file_uploaded))`




6.from this  method we will invoke our model and feed the image to the model

7.Continued in [nextpage](https://github.com/mohanpillimitla/hello/wiki/Loading--model-and-weights)
       