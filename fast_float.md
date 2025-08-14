# 字符串转浮点数性能测试与分析

## 基准测试函数实现

```c
double fast_atof(const char *str) {
  double result = 0.0;
  double sign = 1.0;
  // 跳过空白字符
  while (*str == ' ' || *str == '\t')
    str++;

  // 处理符号
  if (*str == '-') {
    sign = -1.0;
    str++;
  } else if (*str == '+') {
    str++;
  }

  // 处理整数部分
  while (*str >= '0' && *str <= '9') {
    result = result * 10.0 + (*str - '0');
    str++;
  }

  // 处理小数部分
  if (*str == '.') {
    str++;
    double fraction = 0.1;
    while (*str >= '0' && *str <= '9') {
      result += (*str - '0') * fraction;
      fraction *= 0.1;
      str++;
    }
  }

  // 简化处理：忽略科学计数法
  return result * sign;
}
```

# 性能结论  

## 简单格式浮点数 (无inf/NaN/科学计数法，可接受误差):  

        fast_atof 最快 (与atof有微小差别)

## 工业级合规计算:  

        charconv::from_chars 比 strtod/atof 快4-10倍 

        fast_float 比 from_chars快10%  

        fast_atof (容忍误差) 比 fast_float 快10%-30%  

## 计算结果示例  

| 输入字符串 |	fast_atof 结果	| 标准库结果 |
|---------:|----------:|---------:|
|"0.29999999999999999"	| 0.30000000000000009992 |	0.29999999999999998890 |
| "3.14159"	| 3.14159000000000032671 |	3.14158999999999988262 |


## 基准测试结果  

## ASCII 数据测试 (2.09808 MB)  

|方法	|速度 (MB/s) |	吞吐量 (Mfloat/s)	| 误差范围 |
|---------:|----------:|---------:|---------:|
|netlib	| 270.11	| 12.87	| +/- 1.0% |
|doubleconversion	| 247.44	| 11.79	| +/- 1.0% |
|strtod	| 181.26	| 8.64	| +/- 0.9% |
|abseil	| 599.27	| 28.56	| +/- 7.0% | 
|fastfloat	| 1061.73	| 50.60	| +/- 2.8% |
|from_chars	| 952.04	| 45.38	| +/- 3.3% |
|fast_atof	| 1169.92	| 55.76	| +/- 2.6% |

## UTF-16 数据测试 (4.19617 MB)  

|方法	|v速度 (MB/s)	| 吞吐量 (Mfloat/s)	| 误差范围 |
|---------:|----------:|---------:|---------:|
|doubleconversion	| 495.93	| 11.82	| +/- 2.1% |
|fastfloat	| 1985.81 |	47.32	| +/- 5.6% |
