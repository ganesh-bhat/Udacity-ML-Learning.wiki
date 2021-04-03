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
