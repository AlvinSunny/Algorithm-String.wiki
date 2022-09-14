
#### [8\. 字符串转换整数 (atoi)](https://leetcode.cn/problems/string-to-integer-atoi/)

请你来实现一个 myAtoi(string s) 函数，使其能将字符串转换成一个 32 位有符号整数（类似 C/C++ 中的 atoi 函数）。

函数 myAtoi(string s) 的算法如下：

- 读入字符串并丢弃无用的前导空格
- 检查下一个字符（假设还未到字符末尾）为正还是负号，读取该字符（如果有）。 确定最终结果是负数还是正数。 如果两者都不存在，则假定结果为正。
- 读入下一个字符，直到到达下一个非数字字符或到达输入的结尾。字符串的其余部分将被忽略。
- 将前面步骤读入的这些数字转换为整数（即，"123" -> 123， "0032" -> 32）。如果没有读入数字，则整数为 0 。必要时更改符号（从步骤 2 开始）。
- 如果整数数超过 32 位有符号整数范围 [−2^31,  2^31 − 1] ，需要截断这个整数，使其保持在这个范围内。具体来说，小于 −2^31 的整数应该被固定为 −2^31 ，大于 2^31 − 1 的整数应该被固定为 2^31 − 1 。
- 返回整数作为最终结果。

注意：

本题中的空白字符只包括空格字符 ' ' 

除前导空格或数字后的其余字符串外，请勿忽略 任何其他字符

提示：

0 <= s.length <= 200

s 由英文字母（大写和小写）、数字（0-9）、' '、'+'、'-' 和 '.' 组成

![示例.png](https://upload-images.jianshu.io/upload_images/4068785-e27b9211f2cf6f0c.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

思路: 

1、 边界判断字符串是否为空、长度是否大于0

2、一个一个字符扫描遇到空格字符就跳过，寻找真正的开头

3、判断是否带正负号，记录正负号

4、循环转换字符串为数字(i小于字符数组的长度 && 字符需要是数字)

4.1、 一个数字字符减去'0'字符就是十进制数(ASCLL对照表)

4.2、 结果的计算公式 : res = res x 10 + r ; 

4.3、 每轮循环当出现结果超过Integer的最大值时就不能继续了: `res > Integer.MAX_VALUE/10 || res==Integer.MAX_VALUE/10 && r > 7`

4.4、  如果res > Integer.MAX_VALUE/10, 那么res*10 + r得到的值绝对超过了Integer的最大值，因为`r`是正数

4.5、 如果res==Integer.MAX_VALUE/10 那么 r就不能大于Integer的最大值末位数字，2^31-1的末位数字是 `7` 这个可以记下来 或者试出来

```
时间复杂度：O(n)  只进行了一趟扫描, n为字符串的长度
空间复杂度：O(1)  没有多余的变量定义循环内只定义了一个临时变量

class Solution {
    public int myAtoi(String s) {
        
        //0.边界处理
        if(s==null||s.length()==0) return 0;

        //1.定义需要的数据结构
        int res = 0; //不含正负号的结果
        int i = 0;   //扫描索引
        int flag = 1;//正负号
        char[] cs = s.toCharArray();//字符串转字符数组

        //跳过空格字符的位置，要注意越界
        while(i < cs.length && cs[i] == ' '){i++;}
        //第一轮判断正负号,同样要注意越界
        if(i < cs.length && cs[i]=='-') {flag=-1;}
        if(i < cs.length && (cs[i]=='+'||cs[i]=='-')){i++;}
        int tmp = Integer.MAX_VALUE/10; //用来对比是否越界

        //2.循环转换字符串为整数
        while(i < cs.length && Character.isDigit(cs[i])) {
            int r = cs[i]-'0';
            /**
            核心
            res > tmp : 因为res接下来要乘以10 这时候发现已经超过最大值的十分之一了 那肯定越界咯
            res == tmp && r > 7: 等于最大值的十分之一 ，如果在乘以10 那么就得要求加上的末位值不能大于最大值的最后一位 
            而2的31次方减1后 末位值就是7咯 所以 r 不能大于 7
             */
            if((res > tmp) ||(res==tmp && r > 7)) {
                return flag>0?Integer.MAX_VALUE:Integer.MIN_VALUE;
            }
 
            res = res*10 + r;
            i++;
        } 

        //3.返回结果
        return flag>0?res:-res;

    }
}


```

![提交结果.png](https://upload-images.jianshu.io/upload_images/4068785-b4560c32ee71a698.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
