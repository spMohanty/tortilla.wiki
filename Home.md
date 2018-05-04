Welcome to the tortilla wiki!

Tortilla is still in progress 🚧, but almost ready!

# Tutorial

**You always dreamed to use Deep Convolutional Neural Networks to classify images? Tortilla is there for you!**

## Installation

The first step is to clone tortilla on your computer. 

To do so, first install Anaconda3 from this [webpage.]( https://www.anaconda.com/download/) 

Then, on your terminal, create your tortilla environment and activate it:
```
conda create python=3.6 --name tortilla
source activate tortilla
```
Install Pytorch, the package for neural networks:
```
conda install pytorch torchvision -c pytorch
```
If needed, find more detailed instructions for Pytorch installation [here](https://pytorch.org/)


Then, clone and install tortilla on your laptop:
```
git clone https://github.com/spMohanty/tortilla
cd tortilla
pip install -r requirements.txt
```
**Great, you are now ready to use tortilla!**

_You want to be sure everything loaded correctly? Type:_
```
pip install nose
nosetests
```
_This should run 13 tests with success._

## Data 

For this tutorial, a part of the Plantvillage dataset of [crowdAI](https://www.crowdai.org/challenges/plantvillage-disease-classification-challenge) will be used. For simplicity, a fragment of the whole dataset is available at `tests/data/plant_diseases`. 

_You have a powerful installation and want to go big? Download the whole dataset: (⚠️515MB, ~22000images)_
```
wget https://crowdai-prd.s3.eu-central-1.amazonaws.com/dataset_files/1147c608-051e-437f-beed-4e9dccc88ee2/crowdai_train.tar
tar xopf crowdai_train.tar
```

## Prepare, train and predict

### Prepare your dataset

Tortilla needs a specific folder format as well as a validation process of the folder and images. To do so, type: 
```
python scripts/data_preparation/prepare_data.py --input-folder-path=tests/data/plant_diseases --output-folder-path=datasets/plants_demo --dataset-name=plants_demo --max-images-per-class=250
```

This will create a new folder `plants_demo` in `datasets`. In this folder, a `meta.json` file contains all the information about the preparation.

Print it if you want: 
```
python -m json.tool datasets/plants_demo/meta.json
```

_Or if you took the whole dataset:_
```
python scripts/data_preparation/prepare_data.py --input-folder-path=crowdai --output-folder-path=datasets/plants_demo --dataset-name=plants_demo --min-images-per-class=100 --max-images-per-class=500 --no-copy --absolute-path 
```

### Train your model

**Now, you can enter the phase of training a model using a Deep Neural Networks.**

Start training, by typing: 
```
python tortilla-train.py --experiment-name=plants_demo --dataset-dir=datasets/plants_demo
```
⚠️ _this could take 6-8h if you're on a basic laptop, if you just want to have a glimpse on how tortilla works, type instead:_ 

_(still it can take about 1h)_
```
python tortilla-train.py --experiment-name=plants_demo --dataset-dir=datasets/plants_demo --epochs=5
```
Once the training process has started, to visualise it type on a separate terminal tab:
```
# Please do this in a separate terminal tab
source activate tortilla
tensorboard --logdir experiments/plants_demo/tb_logs
```
Then, click on [http://localhost:6006](http://localhost:6006) to see the plots as below: 

Under the graphs section, you will find plots on accuracy, loss and learning rate.

[[https://github.com/spMohanty/tortilla/blob/master/static/images/Tensorboard_graphs.gif]]


Under the images section, you will see the images used for training with data augmentation as well as the confusion matrix evolving through time.


[[https://github.com/spMohanty/tortilla/blob/master/static/images/Tensorboard_images.gif]]


**When your training process finish, you're ready for predicting new images!**

_You don't like Tensorboard or the orange color? Tortilla also supports visdom for visualisation!_

_First, type on a separate terminal tab:_

```
# Please do this in a separate terminal tab
source activate tortilla
python -m visdom.server
```
_Then, just add the argument `--plot-platform=visdom` like underneath:_
```
python tortilla-train.py --experiment-name=plants_demo --dataset-dir=datasets/plants_demo --plot-platform=visdom
```
_Finally, click on [http://localhost:8097](http://localhost:8097)._

_And you will have a beautiful blueish visualisation!_

[[https://github.com/spMohanty/tortilla/blob/master/static/images/visdom.gif]]

### Predict new images

For simplicity again, a prediction file containing new images is already present in `tests/data/prediction/`.

Launch: 
```
python tortilla-predict.py --model-path=experiments/plants_demo/trained_model.net --prediction-dir=tests/data/prediction/*/
```

**When it's finished, congratulations 👍 !! You classified new images thanks to a Deep Neural Network that you have trained.**

**Find your predictions inside the `experiments/plants_demo/predictions/prediction.json` file and compare the class you obtained with the subfolder it comes from.**

Print the `prediction.json` file on terminal:
```
python -m json.tool experiments/plants_demo/predictions/prediction.json
```

And compare!

_Below: in red (`tests/data/prediction/c_*`) the true label and in green the predicted one!_

[[https://github.com/spMohanty/tortilla/blob/master/static/images/Prediction_file.png]]