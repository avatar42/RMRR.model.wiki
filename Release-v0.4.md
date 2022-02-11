
Added classes

```
rydercom
van
suv
truck_pickup
trailer
dog_shepherd
car
truck
person
bicycle
ford
motorcycle
bus
truck_mixer
camper
box_closed
cart
gate
ram
aqua
spectrum
lexus
chevy
cat_white
```
And lowercased all class names. Note some of these were added mainly to reduce false positives like seeing every blurry night vision vehicle as a trash truck or my parcel box or my gate as a truck.

Added selected files from [Kaggle us-license-plates](https://www.kaggle.com/tolgadincer/us-license-plates) that passed detection by [licence-plate custom model](https://github.com/odd86/deepstack_licenceplate_model) and labeled by setting each map to **24 0.501147 0.502242 0.997706 0.995516** since most are cropped images of plates. I prefixed the filenames with uslp_ to indicate the source.

Plus a lot of labeled images from my cameras and more debugging info from the last training run to better illustrate where the strengths and weaknesses of the model are.

Moved image and map files to [Kaggle](https://www.kaggle.com/avatar42/rmrr-model) as the dataset became too large for github


