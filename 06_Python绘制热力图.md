
- 绘制简单的热力图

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


- 相关系数二维矩阵生成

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
         Distribution  BL(X-O)  ...  Edensity(X-Si)  Electronegativity
Element                         ...                                   
P             -1.2770     1.57  ...           0.096               2.19
Ti            -0.1411     1.79  ...           0.057               1.54
Mg             0.3604     1.99  ...           0.018               1.31
```


- 示例演示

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

