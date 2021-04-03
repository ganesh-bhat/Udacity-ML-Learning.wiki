## show progress on the job when something gets stuck for long time
```
import time
from tqdm import tqdm

myList = ['aaa','bbb','ccc','ddd','eee']

for i in tqdm(myList):
    time.sleep(2)
    print(i)
```
