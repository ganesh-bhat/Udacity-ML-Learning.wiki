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