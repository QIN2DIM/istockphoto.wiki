## `IstockPhotoDownloader().__init__()`

1. Clear filters

```python
from istockphoto import IstockPhotoDownloader
from istockphoto import MediaType, Orientations, NumberOfPeople

if __name__ == '__main__':
    # Equivalent to https://www.istockphoto.com/search/2/image?phrase=lizard&page=1
    IstockPhotoDownloader(
        phrase="lizard",
        mediatype=MediaType.UNDEFINED,
        number_of_people=NumberOfPeople.UNDEFINED,
        orientations=Orientations.UNDEFINED
    ).mining()

```

2. Specify the `mediatype` parameter
3. Specify the `number_of_people` parameter
4. Specify the `orientations` parameter
5. Specify the `pages` parameter
6. Specify the `backend` parameter