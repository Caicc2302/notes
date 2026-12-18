**矩阵快速幂**

斐波那契数列
最终Fn的结果为矩阵的左上角位
单位矩阵[[1, 0], [0, 1]]  （F1）

[[1,1],[1,0]] （F2),并用于数列递推

矩阵的思路提供单位矩阵，成为一个可以平方的元素以满足快速幂的实现

A <sup>n-1</sup> =（Fn   Fn-1 

Fn-1 Fn-2)

**广义斐波那契**

 <img width="82" height="34" alt="image" src="https://github.com/user-attachments/assets/47f657c7-de2f-4c7b-8622-a40efd50ba49" />
<img width="122" height="36" alt="image" src="https://github.com/user-attachments/assets/7ff3f0b2-953d-4d1b-90ba-bcc4c387199a" /> 


**HNOI2011_数学作业**

<img width="212" height="62" alt="image" src="https://github.com/user-attachments/assets/355fce9f-f1e6-48c8-b237-2fde652821c1" />

<img width="221" height="66" alt="image" src="https://github.com/user-attachments/assets/125716b1-b50e-4046-b5f1-54831ce1c687" />

1. 找递推关系
2. 明确计算到下一步需要用到的变量，放进同一个向量
3. 整理递推式为前一步递推的线性组合，提取系数
4. 排列系数

**p2822 组合数**

访问统计结果时，定义b[i][j]为0~i行与0~j列内，k的倍数

二维前缀和
b[i][j]= v + b[i-1][j] + b[i][j-1] - b[i-1][j-1]  递推公式，容斥
  c[i][j]=0，v=1
  c[i][j]>0，v=0

**分数取余**
<img width="174" height="33" alt="image" src="https://github.com/user-attachments/assets/2ed0a7da-40af-4d88-88fc-803cb582aec4" />
ans=a*pow(b,p-2,p)%p

**第二类斯特林数**
把n个不同的元素，划分成k个非空、互不重叠的集合，有多少种划分方法。

递推公式：

S(n,k)=k*S(n-1,k)+S(n-1,k-1)

<u>配色逻辑</u>

<img width="140" height="51" alt="image" src="https://github.com/user-attachments/assets/2591dfdc-f325-4315-8350-e8f0348a7cc2" />     <img width="191" height="50" alt="image" src="https://github.com/user-attachments/assets/a188670e-3856-4b81-a4f1-5bdefd2b81ca" />   第二类斯特林数的累加为系数，E(ax)=aE(x)

(X)<sub>3</sub>=X(X-1)(X-2)   (X)<sub>i</sub>表示下降阶乘

(X)<sub>3</sub>=X<sup>3</sup>-3X<sup>2</sup>+2X  拆成系数为第二类斯特林数的形式

k：原来X的幂次。

i：有 i 个不同的位置，每个位置进行一次选择。

j：这些位置最终被划分成 j 个非空组，也就是出现了 j 种不同的选择。

S(i,j)：把 i 个位置分成 j 组的方法数。

(X)<sub>j</sub>：从 X 种选择中，为 j 个组分配互不相同的选择的方法数。

**差分原理**

P1450 [HAOI2008] 硬币购物 

完全背包计算硬币不受限制时的情况，减去硬币超过限制时的所有情况，即为符合条件的情况

**容斥**
奇数前为负号，偶数前正号
f[s]−card(A)−card(B)−card(C)−card(D)

+card(A∩B)+card(A∩C)+card(A∩D)+card(B∩C)+card(B∩D)+card(C∩D)

−card(A∩B∩C)−card(A∩B∩D)−card(A∩C∩D)−card(B∩C∩D)

+card(A∩B∩C∩D)

**完全背包求方案数**

dp[j]表示已经遍历过的面值求总金额为j的方案数，初值为0

dp[j]=dp[j]+dp[j-w]

**完全背包求最大重量**

dp[j]=\max(dp[j],dp[j-w]+v)

- dp[j]：不拿当前物品。
- dp[j-w]+v：拿一个当前物品。
- max()：选择价值更大的方案。

**乘法逆元**

https://www.luogu.com.cn/problem/solution/P3811

<img width="145" height="20" alt="image" src="https://github.com/user-attachments/assets/bdac55c3-a29f-4148-b2e1-f2e3f3040cd1" />

a模p的乘法逆元定义为：找到一个数x，使得a乘以x后，除以p的余数是 1

x为a在模p意义下的乘法逆元  （mod p)表示在模p意义下

可以与倒数关联。3*1/3=1，互为倒数

而a*x在mod p意义下=1且互质，则x为乘法逆元

**费马小定理**

若p为素数，a为正整数，且a、p互质（不一定都为素数）。 则有a<sup>p−1</sup>≡1(mod p)。

放入原式，就可以得到：

a∗x≡1(mod p)

a∗x≡a<sup>p−1</sup>(mod p)

x≡a<sup>p−2</sup>(mod p)

<u>再利用快速幂计算</u>

p=ki+r

递推公式：inv[i]=(p-k)*inv[r] mod p

**sys库**

**错位排列**

D<sub>0</sub>=1  D<sub>1</sub>=0  D<sub>2</sub>=1

D<sub>n</sub>=(n-1)(D<sub>n-1</sub>+D<sub>n-2</sub>)

D<sub>n</sub>n个项，任意选择第a项，放到b的位置上，b拎出来，有两种放置：放在a上时，a和b看作互换，剩下D<sub>n-2</sub>;除去放在b上的a，即已固定b位置和数字a，把b放在a和b以外的位置上，有D<sub>n-1</sub>种。

**裴蜀定理**

gcd( )	求最大公约数

对于任意两个整数a,b，如果gcd(a,b)=d，那么一定存在整数x,y，使得ax+by=d

用于判断ax+by=c,有没有整数解。当a和b的公约数能够整除c时，有整数解

import math
print(math.gcd(12,18))  # 6

辗转相除法
def gcd(a,b):
    while b:
        a,b=b,a%b
    return a

