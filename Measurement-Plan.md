# 算法测评



## 纯写模式负载测评

Exp1

| cache space | 16GB | 24GB | 32GB | 40GB |
| ----------- | ---- | ---- | ---- | ---- |
| cars        |   ✔   |  ✔    |  ✔    |  ✔    | 
| most        |   ✔   |  ✔    |  ✔    |  ✔    | 
| lruzone     |      |      |      |      |



✅Exp2 Emu 

| cache space  | 16GB | 24GB | 32GB | 40GB |
| ------------ | ---- | ---- | ---- | ---- |
| cars         |   ✔   |  ✔    |  ✔    |  ✔    |
| cars-partRMW |   ✔   |  ✔    |  ✔    |  ✔    |



## 读写混合负载测评

Exp1

| cache space | 16GB | 24GB | 32GB | 40GB |
| ----------- | ---- | ---- | ---- | ---- |
| cars        |  ✔    |      |      |      |
| cars 3-7    |      |      |      |      |
| cars 5-5    |  ✔    |      |      |      |
| cars 7-3    |      |      |      |      |
| cars 0-10   |      |      |      |      |


Exp2

| cache space    | 16GB | 24GB | 32GB | 40GB |
| -------------- | ---- | ---- | ---- | ---- |
| most costModel |      |      |      |      |
| most 3-7       |      |      |      |      |
| most 5-5       |      |      |      |      |
| most 7-3       |      |      |      |      |
| most 0-10      |      |      |      |      |

Exp3
同样的exp1换成systor17的trace重新测一遍。应该可以看到不同的读写缓存占用曲线。

