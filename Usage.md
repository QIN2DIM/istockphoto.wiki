## Overview

## IstockPhotoDownloader

### Initialization parameters

| parameter        | required | Type    | description                                                  |
| ---------------- | -------- | ------- | ------------------------------------------------------------ |
| phrase           | YES      | string  | Search Keywords                                              |
| mediatype        | NO       | string  | See more `MediaType()`                                       |
| number_of_people | NO       | string  | See more `NumberOfPeople()`                                  |
| orientations     | NO       | string  | See more `Orientations()`                                    |
| pages            | NO       | int     | Number of pages collected.  `pages∈[1, 20]`. Generally, there are 60 downloadable images per page.                  |
| flag             | NO       | boolean | The name of the parent file where the dataset is stored, the default is `phrase`.Just keep the default. Otherwise` flag = "undefined"` |
| backend          | NO       | sting   | File storage path. By default, a new folder named `istock_dataset` is created in the current directory to store all images |



### Mining concurrent power

### Search image by image

## MediaType
```python
class MediaType:
    PHOTOS = "photography"
    ILLUSTRATIONS = "illustration"
    VECTORS = "illustration&assetfiletype=eps"
    UNDEFINED = "undefined"
    
    OPTIONAL = {PHOTOS, ILLUSTRATIONS, VECTORS, UNDEFINED}
    DEFAULT = PHOTOS
```

## NumberOfPeople
```python
class NumberOfPeople:
    NO_PEOPLE = "none"
    ONE_PERSON = "one"
    TWO_PEOPLE = "two"
    GROUP_OF_PEOPLE = "group"
    UNDEFINED = "undefined"

    OPTIONAL = {NO_PEOPLE, ONE_PERSON, TWO_PEOPLE, GROUP_OF_PEOPLE, UNDEFINED}
    DEFAULT = NO_PEOPLE
```

## Orientations
```python
class Orientations:
    SQUARE = "square"
    VERTICAL = "vertical"
    HORIZONTAL = "horizontal"
    PANORAMIC_VERTICAL = "panoramicvertical"
    PANORAMIC_HORIZONTAL = "panoramichorizontal"
    UNDEFINED = "undefined"

    OPTIONAL = {SQUARE, VERTICAL, HORIZONTAL, PANORAMIC_VERTICAL, PANORAMIC_HORIZONTAL, UNDEFINED}
    DEFAULT = SQUARE
```