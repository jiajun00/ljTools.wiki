Welcome to the ljTools wiki!

## 使用方法

### 日期类型
* **获取年月日**

&emsp;&emsp; _方法：getNowDate(type)_

&emsp;&emsp; _参数：type &emsp;'1'、输出格式（YYYY/MM/DD）;&emsp;&emsp;'2'、输出格式（YYYY/MM/DD）_
```javascript
import { getNowDate } from 'ljTools';

const date = getNowDate();
```
* **获取星期**

&emsp;&emsp; _方法：getWeek(type)_

&emsp;&emsp; _参数：type &emsp;默认'1'、输出大写，如：日、一、二 ;&emsp;&emsp;'2'、输出数字，如：1、2、7_
```javascript
import { getWeek } from 'ljTools';

const date = getWeek();
```