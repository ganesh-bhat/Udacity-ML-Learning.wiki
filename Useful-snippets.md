## show progress on the job when something gets stuck for long time
```python
import time
from tqdm import tqdm

myList = ['aaa','bbb','ccc','ddd','eee']

for i in tqdm(myList):
    time.sleep(2)
    print(i)
```
Better real world Example
```python
print("Processing train words.")
words_train = [review_to_words(review) for review in tqdm(data_train)]
print("Processing test words.")
words_test = [review_to_words(review) for review in tqdm(data_test)]
```
Reference : [Progress bar in python](https://datatofish.com/progress-bar-python/)

## Python Generators
They are simple methods, that instead of using return inside for-loop, uses yield 
It allows you to call next on the returned generator, so that the next value can be seen, instead of iteratoring it fully.
( its a mechanism to lazy loop a given set of values - similar to iterator )

It kind of pauses your for-loop

```python
def get_sample(in_X, in_XV, in_Y):
    for idx, smp in enumerate(in_X):
        res = round(float(xgb_predictor.predict(in_XV[idx])))
        if res != in_Y[idx]:
            yield smp, in_Y[idx]
```

now you can call next as many times as you want to get the next value

```python
#run and get the generator
gn = get_sample(new_X, new_XV, new_Y)

#keep calling next to get next set of values. 
print(next(gn))
```
Reference: [https://wiki.python.org/moin/Generators](wiki on generators)

# Pandas
`pd.dropna(axis=0)`
* axis referred here for rows, this is going to drop any rows that has any incomplete data.
[Reference](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.dropna.html)

# Standardization vs Normalization
* Normalization typically means rescales the values into a range of [0,1]. 
* Standardization typically means rescales data to have a mean of 0 and a standard deviation of 1 (unit variance)

[Referece and tutorial](https://towardsdatascience.com/normalization-vs-standardization-quantitative-analysis-a91e8a79cebf)

# upload data to Sagemaker s3

1.Convert data to csv
```python
# import json for formatting data
import json
import os # and os for saving

def write_json_dataset(time_series, filename): 
    with open(filename, 'wb') as f:
        # for each of our times series, there is one JSON line
        for ts in time_series:
            json_line = json.dumps(series_to_json_obj(ts)) + '\n'
            json_line = json_line.encode('utf-8')
            f.write(json_line)
    print(filename + ' saved.')
```
2. save file locally in notebook

```python
#write files

# directories to save train/test data
train_key = os.path.join(data_dir, 'train.json')
test_key = os.path.join(data_dir, 'test.json')

# write train/test JSON files
write_json_dataset(time_series_training, train_key)        
write_json_dataset(time_series, test_key)
```

3. Upload to s3
```python
import boto3
import sagemaker

sagemaker_session = sagemaker.Session()
bucket = sagemaker_session.default_bucket()

# use the name of the file created before and its path to upload here
prefix = 'timeseries'
train_path = sagemaker_session.upload_data(path='json_energy_data/train.json', bucket=bucket, key_prefix=prefix)
test_path =  sagemaker_session.upload_data(path='json_energy_data/test.json', bucket=bucket, key_prefix=prefix)

# check locations and see if we have uploaded
print('Training data is stored in: '+ train_path)
print('Test data is stored in: '+ test_path)

```
4.optionally enumerate all files in s3 or you can read from file that exists

```python
obj_list=s3_client.list_objects(Bucket=bucket_name)
# print object(s)in S3 bucket
files=[]
for contents in obj_list['Contents']:
    files.append(contents['Key'])
    
print(files)
```

# Typical estimator creation
```
# define a PCA model
from sagemaker import PCA

# this is current features - 1
# you'll select only a portion of these to use, later
N_COMPONENTS=33

pca_SM = PCA(role=role,
             train_instance_count=1,
             train_instance_type='ml.c4.xlarge',
             output_path=output_path, # specified, above
             num_components=N_COMPONENTS, 
             sagemaker_session=session)
```


# Generic estimator creation when out of the box is not available
1. Get the image
```
from sagemaker.amazon.amazon_estimator import get_image_uri

image_name = get_image_uri(boto3.Session().region_name, # get the region
                           'forecasting-deepar') # specify image
```

2. Create estimator
```
from sagemaker.estimator import Estimator


# define location to store model artifacts
prefix = 'timeseries-out'

output_path='s3://{}/{}/output'.format(bucket, prefix)
print('Resulting artefact will be in: {}'.format(output_path))

# instantiate a DeepAR estimator
estimator = Estimator(
             sagemaker_session = sagemaker_session,
             image_uri = image_name,
             role=role,
             train_instance_count=1,
             train_instance_type='ml.c4.xlarge',
             output_path=output_path)
```