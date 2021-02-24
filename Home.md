# Welcome to the Roboturk Real Robot Dataset Wiki!

We present basic code blocks to download, parse the dataset, and then train the video prediction model. A full breakdown of the HDF5 structure is in another page (HDF5 Structure Documentation)

## Installation and Downloads

You can install the parsing and video prediction related scripts and run the following commands for the repository:

``` shell
git clone https://github.com/StanfordVL/roboturk_real_dataset.git
cd roboturk_real_dataset
pip install -r requirements.txt
``` 
We have three portions of the dataset, one for each task: 

1. Laundry Layout (17.2 GB)
2. Object Search (18.8 GB)
3. Tower Creation (18.8 GB)

``` shell
# Full Dataset

# Laundry Layout
wget http://downloads.cs.stanford.edu/downloads/roboturk_real_dataset/SawyerLaundryLayout_dataset.zip 
unzip SawyerLaundryLayout_dataset.zip 
# Object Search
wget http://downloads.cs.stanford.edu/downloads/roboturk_real_dataset/SawyerObjectSearch_dataset.zip
unzip SawyerObjectSearch_dataset.zip
# Tower Creation
wget http://downloads.cs.stanford.edu/downloads/roboturk_real_dataset/SawyerTowerCreation_dataset.zip
unzip SawyerTowerCreation_dataset.zip
```

We also have the respective miniature version of the dataset where we subsampled 10 demonstrations from each larger dataset, making it easier for exploration.

1. Laundry Layout (202 MB)
2. Object Search (355 MB)
3. Tower Creation (310 MB)

``` shell
# Mini Dataset

# Laundry Layout
wget http://downloads.cs.stanford.edu/downloads/roboturk_real_dataset/SawyerLaundryLayout_mini_dataset.zip
unzip SawyerLaundryLayout_mini_dataset.zip
# Object Search
wget http://downloads.cs.stanford.edu/downloads/roboturk_real_dataset/SawyerObjectSearch_mini_dataset.zip
unzip SawyerObjectSearch_mini_dataset.zip
# Tower Creation
wget http://downloads.cs.stanford.edu/downloads/roboturk_real_dataset/SawyerTowerCreation_mini_dataset.zip
unzip SawyerTowerCreation_mini_dataset.zip
```

## Parsing the Dataset

We have implemented scripts to iterate through the HDF5 file and split the resulting demonstrations into train/val/test for the purposes of video prediction. We have provided documentation on the HDF5 file under the [HDF5 page](https://github.com/StanfordVL/roboturk_real_dataset/wiki/HDF5-Structure-Documentation) on the wiki.

Here's an example code block for reading in the demonstrations:
``` python
f = h5py.File('SawyerLaundryLayout, 'r')
data = f['data']

for key in data.keys():
    user = data[key]
    demo_ids = user.keys()
       
    for demo_id in demo_ids:
        all_demo_attrs = dict(user[demo_id].attrs)
        robot_obs_keys = user[demo_id]['robot_observation'].keys()
        user_keys = user[demo_id]['user_control'].keys()
```

Alternatively, you can run the full python script with the HDF5 input as the flag.
``` shell

python scripts/parse_aligned_hdf5.py --hdf5_input=SawyerLaundryLayout_aligned_dataset.hdf5

```

## Training the Video Prediction Model

We will walk through the generation of the data and then the training.

We split the data using two scripts:

``` shell 

python scripts/generate_files.py \
--hdf5_input=SawyerLaundryLayout_aligned_dataset.hdf5 \
--output=all_demos.txt \
--video_dir=SaywerLaundryLayout

python scripts/split_files.py \
--hdf5_input=SawyerLaundryLayout_aligned_dataset.hdf5 \
--files=all_demos.txt \
--train_split=0.7 \
--eval_split=0.2 \
--test_split=0.1 \
--problem=SawyerLaundryLayout

```

Place the text files where the `video_prediction/roboturk_split_video.py` can view it, specifically on these [lines](https://github.com/StanfordVL/roboturk_real_dataset/blob/master/video_prediction/roboturk_split_video.py#L215).

Change the directories in the data generators in `video_prediction/run_svl_towel_datagen.sh` and `video_prediction/run_svl_towel.sh` to where your data is stored and the github directory is stored. 

Run the following script to generate the TF Records for tensor2tensor:

``` shell

bash run_svl_towel_datagen.sh

```

Then when the records have been generated, run the following:

``` shell
bash run_svl_towel.sh
```