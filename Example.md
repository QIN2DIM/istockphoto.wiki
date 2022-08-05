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

2. Specify the [`mediatype`](https://github.com/QIN2DIM/istockphoto/wiki/Usage#numberofpeople:~:text=image%20by%20image-,MediaType,-class%20MediaType%3A) parameter
3. Specify the [`number_of_people`](https://github.com/QIN2DIM/istockphoto/wiki/Usage#orientations:~:text=DEFAULT%20%3D%20PHOTOS-,NumberOfPeople,-class%20NumberOfPeople%3A) parameter
4. Specify the [`orientations`](https://github.com/QIN2DIM/istockphoto/wiki/Usage#orientations:~:text=DEFAULT%20%3D%20NO_PEOPLE-,Orientations,-class%20Orientations%3A) parameter
5. Specify the `pages` parameter
6. Specify the `backend` parameter

## `IstockPhotoDownloader().mining()`

1. Specify the `concurrent_power` paramter

## `IstockPhotoDownloader().more_like_this()`

1. Specify the `istock_id` parameter
2. Specify the `similar` parameter