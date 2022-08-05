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

## NumberOfPeople

## Orientations