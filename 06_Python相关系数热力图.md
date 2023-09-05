### 1. 绘制简单热力图
---

```python
import numpy as np
import seaborn as sns
import matplotlib.pyplot as plt

# 创建一个示例数据集（二维数组）
data = np.random.rand(5, 5)

# 使用Seaborn设置绘图样式
sns.set()

# 使用sns.heatmap()绘制热力图
plt.figure(figsize=(8, 6))
sns.heatmap(data, annot=True, cmap='coolwarm', linewidths=0.5)

# 添加标题和标签
plt.title('Heatmap Example')
plt.xlabel('X-axis')
plt.ylabel('Y-axis')

# 显示热力图
plt.show()
```

:dart: 二维数组(对应相关系数矩阵)

```
[[0.68972186 0.56360496 0.05990044 0.92045314 0.46344738]
 [0.25402545 0.68383552 0.85360651 0.80468759 0.03295448]
 [0.05993974 0.77428624 0.03954027 0.15857461 0.63917742]
 [0.73208674 0.09074295 0.98055228 0.40418252 0.52016324]
 [0.93199871 0.92313477 0.63541021 0.86438306 0.20729728]]
```

:heart: 热力图示例

<p align="center">
  <img src="https://github.com/Yiwei666/01_python_script/blob/main/image/simpleHeatMap.png?raw=true" alt="Image Description" width="500">
</p>


### 2. 相关系数二维矩阵生成
---

```python
import pandas as pd

# 从data.txt文件中读取数据，假设第一列是索引列
data = pd.read_csv('data.txt', sep='\t', index_col=0)

# 使用corr方法计算相关性矩阵，排除第一列
correlation_matrix = data.iloc[:, :].corr()

print(correlation_matrix)

# 将相关性矩阵转换为二维数组
correlation_array = correlation_matrix.values

print(correlation_array)
```

:dart: data.txt原始表格数据结构

```
Element  Distribution  X-O_BL  X-Si_BL
P         -1.277         1.57    2.33
Ti        -0.1411        1.79    2.59
Mg         0.3604        1.99    2.82
```

注意：返回的 DataFrame 数据结构中  Element 列为索引列，不同于常规的数据列



✍️ **pd.read_csv相关语法**

```python

data = pd.read_csv('data.txt', sep='\t', index_col=0)

df = pd.read_csv('data.txt', index_col=0, header=0, delimiter='\t')

# 打印数据框
print(df)

```

这里的关键点是：

1. `index_col=0 `指定将文件的第一列作为索引列。

2. `header=0 `指定将文件的第一行作为列名行。如果不设置这个参数，pandas 默认会将第一行作为数据行而不是列名行。

3. `delimiter='\t' `指定文件中的分隔符。这里假设文件中的数据是用制表符分隔的。如果是逗号分隔，可以将 delimiter 参数设置为逗号 ','。

- 要查看DataFrame的列名所在的第一行，可以使用df.columns属性，如下所示：

```python

# 查看表格的第一行，即列名所在行
column_names = df.columns
print(column_names)
```

◻️ 结果示例
```
[3 rows x 14 columns]
Index(['Distribution', 'BL(X-O)', 'BL(X-Si)', 'MBO(X-O)', 'MBO(X-Si)',
       'MC(Si)', 'MC(Silicate)', 'ΔPMF(X-O)', 'ΔPMF(X-Si)', 'CN(X-O)',
       'CN(X-Si)', 'Edensity(X-O)', 'Edensity(X-Si)', 'Electronegativity'],
      dtype='object')
```


- 查看数据的前几行或后几行：

```python

# 查看前几行，默认为前5行
print(df.head())

# 查看后几行，默认为后5行
print(df.tail())
```

◽ 结果示例
```
         Distribution  BL(X-O)  ...  Edensity(X-Si)  Electronegativity
Element                         ...                                   
P             -1.2770     1.57  ...           0.096               2.19
Ti            -0.1411     1.79  ...           0.057               1.54
Mg             0.3604     1.99  ...           0.018               1.31

[3 rows x 14 columns]
         Distribution  BL(X-O)  ...  Edensity(X-Si)  Electronegativity
Element                         ...                                   
P             -1.2770     1.57  ...           0.096               2.19
Ti            -0.1411     1.79  ...           0.057               1.54
Mg             0.3604     1.99  ...           0.018               1.31

[3 rows x 14 columns]
```

- 选择单行：

```python

row = df.loc['P']  # 选择Element为'P'的行
print(row)
```

◽ 结果示例
```
Distribution        -1.277
BL(X-O)              1.570
BL(X-Si)             2.330
MBO(X-O)             1.330
MBO(X-Si)            0.670
MC(Si)               0.065
MC(Silicate)         0.700
ΔPMF(X-O)            5.460
ΔPMF(X-Si)           1.220
CN(X-O)              3.870
CN(X-Si)             3.780
Edensity(X-O)        0.195
Edensity(X-Si)       0.096
Electronegativity    2.190
Name: P, dtype: float64
```

- 选择单列：

```python

element_column = df['Distribution']
print(element_column)
```

◽ 结果示例
```
Element
P    -1.2770
Ti   -0.1411
Mg    0.3604
Name: Distribution, dtype: float64
```

- 选择多行和多列的子集：

```python

subset = df.loc[['P', 'Mg'], ['Distribution', 'X-O_BL']]
print(subset)
```

◽ 结果示例
```
         Distribution  BL(X-O)
Element                       
P             -1.2770     1.57
Mg             0.3604     1.99
```

- 如果你想查看索引列的所有值，你可以使用以下方式：

```python

# 查看索引列的所有值
index_column_values = df.index
print(index_column_values)
```




:dart: **correlation_matrix 相关系数矩阵**

```
                   Distribution   BL(X-O)  ...  Edensity(X-Si)  Electronegativity
Distribution           1.000000  0.981513  ...       -0.975883          -0.998809
BL(X-O)                0.981513  1.000000  ...       -0.999622          -0.971005
BL(X-Si)               0.982985  0.999969  ...       -0.999376          -0.972852
MBO(X-O)              -0.907592 -0.971171  ...        0.977356           0.886025
MBO(X-Si)             -0.969057 -0.998385  ...        0.999569           0.955858
MC(Si)                 0.720504  0.839907  ...       -0.854505          -0.685810
MC(Silicate)           0.959906  0.995812  ...       -0.997949          -0.945085
ΔPMF(X-O)             -0.983480 -0.999944  ...        0.999276           0.973476
ΔPMF(X-Si)            -0.692254 -0.817576  ...        0.833092           0.656217
CN(X-O)                0.995924  0.960251  ...       -0.952217          -0.999139
CN(X-Si)               0.997613  0.965955  ...       -0.958480          -0.999794
Edensity(X-O)         -0.841650 -0.929448  ...        0.939236           0.814298
Edensity(X-Si)        -0.975883 -0.999622  ...        1.000000           0.964069
Electronegativity     -0.998809 -0.971005  ...        0.964069           1.000000
```


### 3. 示例演示
---

```python
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt

# 从data.txt文件中读取数据，假设第一列是索引列
data = pd.read_csv('data.txt', sep='\t', index_col=0)

# 使用corr方法计算相关性矩阵，排除第一列
correlation_matrix = data.iloc[:, :].corr()

# 获取变量名列表
variable_names = correlation_matrix.columns.tolist()

# 将相关性矩阵转换为二维数组
correlation_array = correlation_matrix.values

# 使用Seaborn设置绘图样式，并增大字号
sns.set(font_scale=1.2)

# 使用sns.heatmap()绘制热力图
plt.figure(figsize=(10, 8))
heatmap = sns.heatmap(correlation_array, annot=True, cmap='coolwarm', linewidths=0.5, square=True, xticklabels=variable_names, yticklabels=variable_names, vmin=-1, vmax=1)

# 调整横轴标签位置和旋转角度，并设置标签加粗
heatmap.set_xticklabels(heatmap.get_xticklabels(), rotation=45, fontsize=15, fontweight='bold')
heatmap.set_yticklabels(heatmap.get_yticklabels(), fontsize=15, fontweight='bold')

# 获取colorbar对象
cbar = heatmap.collections[0].colorbar

# 设置colorbar上刻度数值的字体加粗
cbar.ax.tick_params(labelsize=16, width=2, labelcolor='black')

# 添加标题
# plt.title('Correlation Heatmap')

# 显示热力图
plt.show()
```

### 参考资料
---

✅ DataFrame: https://github.com/Yiwei666/11_kaggle_ML/wiki/07_DataFrame%E6%95%B0%E6%8D%AE%E7%BB%93%E6%9E%84

✅ emoji: https://github.com/ikatyang/emoji-cheat-sheet/blob/master/README.md
