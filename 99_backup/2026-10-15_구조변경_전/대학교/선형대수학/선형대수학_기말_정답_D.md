# 📗 선형대수학 기말고사 정답 및 풀이 — Set D (1 ~ 20번)

> 📄 문제: `선형대수학_기말_연습문제_D.md`

---

## 🗂️ 8주차

### 문제 1 풀이

$$A=\begin{pmatrix}1&3&1&0\\0&1&2&1\\-1&-2&1&1\end{pmatrix}$$

**행 축소:**

$$R_3\leftarrow R_3+R_1=(0,1,2,1)=R_2\implies R_3-R_2=\mathbf{0}$$

$$\text{RREF} 중간:\begin{pmatrix}1&3&1&0\\0&1&2&1\\0&0&0&0\end{pmatrix}$$

$$R_1\leftarrow R_1-3R_2\to(1,0,-5,-3)$$

$$\text{RREF}=\begin{pmatrix}1&0&-5&-3\\0&1&2&1\\0&0&0&0\end{pmatrix}$$

$$\boxed{\text{rank}(A)=2}$$

**행공간 기저:** $\{(1,0,-5,-3),\ (0,1,2,1)\}$

**열공간 기저** (원래 $A$의 1열, 2열):

$$\left\{\begin{pmatrix}1\\0\\-1\end{pmatrix},\ \begin{pmatrix}3\\1\\-2\end{pmatrix}\right\}$$

**영공간 기저:** 자유변수 $x_3=s,\ x_4=t$이면 $x_1=5s+3t,\ x_2=-2s-t$

$$\left\{(5,-2,1,0)^T,\ (3,-1,0,1)^T\right\}$$

---

### 문제 2 풀이

$$B=\begin{pmatrix}3&6&0\\1&2&1\\2&4&2\\0&0&1\end{pmatrix}$$

**행 축소** ($R_1\leftrightarrow R_2$ 후):

$R_2\leftarrow R_2-3R_1=(0,0,-3)$, $R_3\leftarrow R_3-2R_1=(0,0,0)$

$R_2\leftrightarrow R_4$: $(0,0,1)$이 2행으로,  $R_1\leftarrow R_1-R_2=(1,2,0)$, $R_4\leftarrow R_4+3R_2=(0,0,0)$

$$\text{RREF}=\begin{pmatrix}1&2&0\\0&0&1\\0&0&0\\0&0&0\end{pmatrix}$$

$$\boxed{\text{rank}(B)=2}$$

**행공간 기저:** $\{(1,2,0),\ (0,0,1)\}$

**열공간 기저** (원래 $B$의 1열, 3열):

$$\left\{\begin{pmatrix}3\\1\\2\\0\end{pmatrix},\ \begin{pmatrix}0\\1\\2\\1\end{pmatrix}\right\}$$

**영공간 기저:** 자유변수 $x_2=t$이면 $x_1=-2t,\ x_3=0$

$$\left\{(-2,1,0)^T\right\}$$

---

### 문제 3 풀이

$$C=\begin{pmatrix}1&0&1&2\\0&1&-1&3\\2&3&-1&7\end{pmatrix}$$

**행 축소:**

$$R_3\leftarrow R_3-2R_1=(0,3,-3,3),\quad R_3\leftarrow R_3-3R_2=(0,0,0,-6)$$

$$R_3\leftarrow R_3/(-6)=(0,0,0,1)$$

$$R_1\leftarrow R_1-2R_3=(1,0,1,0),\quad R_2\leftarrow R_2-3R_3=(0,1,-1,0)$$

$$\text{RREF}=\begin{pmatrix}1&0&1&0\\0&1&-1&0\\0&0&0&1\end{pmatrix}$$

$$\boxed{\text{rank}(C)=3}$$

**행공간 기저:** $\{(1,0,1,0),\ (0,1,-1,0),\ (0,0,0,1)\}$

**열공간 기저** (원래 $C$의 1열, 2열, 4열):

$$\left\{\begin{pmatrix}1\\0\\2\end{pmatrix},\ \begin{pmatrix}0\\1\\3\end{pmatrix},\ \begin{pmatrix}2\\3\\7\end{pmatrix}\right\}$$

**영공간 기저:** 자유변수 $x_3=t$이면 $x_1=-t,\ x_2=t,\ x_4=0$

$$\left\{(-1,1,1,0)^T\right\}$$

> **검증:** $1+3=4$ ✓

---

## 🗂️ 9주차

### 문제 4 풀이 — Norm

$\langle\mathbf{u},\mathbf{v}\rangle=3u_1v_1+u_2v_2$, $\mathbf{w}=(2,3)$

$$\|\mathbf{w}\|=\sqrt{3\cdot4+1\cdot9}=\sqrt{12+9}=\boxed{\sqrt{21}}$$

---

### 문제 5 풀이 — Distance

$\mathbf{u}=(1,2),\ \mathbf{v}=(-1,4)$

$$\mathbf{u}-\mathbf{v}=(2,-2),\quad d=\sqrt{3\cdot4+1\cdot4}=\sqrt{12+4}=\sqrt{16}=\boxed{4}$$

---

## 🗂️ 10주차

### 문제 6 풀이 — 그람-슈미트

$\mathbf{v}_1=(2,0,1),\ \mathbf{v}_2=(1,1,0)$

**Step 1.** $\mathbf{u}_1=(2,0,1),\ \|\mathbf{u}_1\|^2=5,\ \mathbf{e}_1=\dfrac{1}{\sqrt{5}}(2,0,1)$

**Step 2.**

$$\text{proj}=\frac{\langle\mathbf{v}_2,\mathbf{u}_1\rangle}{\|\mathbf{u}_1\|^2}\mathbf{u}_1=\frac{2+0+0}{5}(2,0,1)=\left(\frac{4}{5},0,\frac{2}{5}\right)$$

$$\mathbf{u}_2=(1,1,0)-\left(\frac{4}{5},0,\frac{2}{5}\right)=\left(\frac{1}{5},1,-\frac{2}{5}\right)$$

$$\|\mathbf{u}_2\|^2=\frac{1}{25}+1+\frac{4}{25}=\frac{6}{5},\quad\|\mathbf{u}_2\|=\frac{\sqrt{30}}{5}$$

$$\mathbf{e}_2=\frac{5}{\sqrt{30}}\left(\frac{1}{5},1,-\frac{2}{5}\right)=\frac{1}{\sqrt{30}}(1,5,-2)$$

$$\boxed{\left\{\mathbf{e}_1=\frac{1}{\sqrt{5}}(2,0,1),\quad\mathbf{e}_2=\frac{1}{\sqrt{30}}(1,5,-2)\right\}}$$

> **검증:** $\langle\mathbf{e}_1,\mathbf{e}_2\rangle=\frac{1}{\sqrt{150}}(2+0-2)=0$ ✓

---

### 문제 7 풀이 — 직교 여공간

$\mathbf{x}\in W^\perp$ 조건:

$$\langle\mathbf{x},(1,1,0)\rangle=x_1+x_2=0\implies x_1=-x_2$$
$$\langle\mathbf{x},(0,1,1)\rangle=x_2+x_3=0\implies x_3=-x_2$$

$x_2=t$이면 $x_1=-t,\ x_3=-t$

$$\boxed{W^\perp\ \text{의 기저:}\ \{(-1,1,-1)\}}$$

> **검증:** $\langle(-1,1,-1),(1,1,0)\rangle=-1+1=0$ ✓, $\langle(-1,1,-1),(0,1,1)\rangle=1-1=0$ ✓

---

### 문제 8 풀이 — 직교 분해 ①

$W=\text{span}\{(1,1,0)\},\ \mathbf{v}=(2,4,3)$

$$\mathbf{w}=\frac{\langle\mathbf{v},(1,1,0)\rangle}{\|(1,1,0)\|^2}(1,1,0)=\frac{2+4}{2}(1,1,0)=3(1,1,0)=(3,3,0)$$

$$\mathbf{w}^\perp=(2,4,3)-(3,3,0)=(-1,1,3)$$

$$\boxed{(2,4,3)=\underbrace{(3,3,0)}_{\in W}+\underbrace{(-1,1,3)}_{\in W^\perp}}$$

> **검증:** $\langle(-1,1,3),(1,1,0)\rangle=-1+1+0=0$ ✓

---

### 문제 9 풀이 — 직교 분해 ②

$W=\text{span}\{(1,0,0),(0,0,1)\}$, $\mathbf{v}=(3,2,5)$

직교 확인: $\langle(1,0,0),(0,0,1)\rangle=0$ ✓

$$\text{proj}_1=\frac{\langle\mathbf{v},(1,0,0)\rangle}{1}(1,0,0)=3(1,0,0)=(3,0,0)$$

$$\text{proj}_2=\frac{\langle\mathbf{v},(0,0,1)\rangle}{1}(0,0,1)=5(0,0,1)=(0,0,5)$$

$$\mathbf{w}=(3,0,5),\quad\mathbf{w}^\perp=(3,2,5)-(3,0,5)=(0,2,0)$$

$$\boxed{(3,2,5)=\underbrace{(3,0,5)}_{\in W}+\underbrace{(0,2,0)}_{\in W^\perp}}$$

> **검증:** $\langle(0,2,0),(1,0,0)\rangle=0$ ✓, $\langle(0,2,0),(0,0,1)\rangle=0$ ✓

---

## 🗂️ 11주차

### 문제 10 풀이 — 선형사상 증명

$T(x,y,z)=(3x-z,\ y+2z)$

**① 덧셈 보존:**

$$T(\mathbf{u}+\mathbf{v})=\bigl(3(x_1+x_2)-(z_1+z_2),\ (y_1+y_2)+2(z_1+z_2)\bigr)=T(\mathbf{u})+T(\mathbf{v})\ \checkmark$$

**② 스칼라곱 보존:**

$$T(c\mathbf{u})=(3cx-cz,\ cy+2cz)=c(3x-z,\ y+2z)=cT(\mathbf{u})\ \checkmark$$

$\therefore T$는 선형사상이다. $\blacksquare$

---

### 문제 11 풀이 — 선형 아님 증명

$T(x,y)=(x^2-y^2,\ x+y)$

**스칼라곱 위반:**

$$T(c\cdot(1,0))=T(c,0)=(c^2,\ c)$$
$$cT(1,0)=c(1,0)=(c,\ c)$$

$c=2$이면 $T(2,0)=(4,2)$이고 $2T(1,0)=(2,2)$이므로 $(4,2)\neq(2,2)$

$\therefore T$는 선형사상이 아니다. $\blacksquare$

---

### 문제 12 풀이 — 핵공간 · 상공간 ①

$T(x,y,z)=(x+z,\ y-z)$

$$[T]=\begin{pmatrix}1&0&1\\0&1&-1\end{pmatrix}$$

이미 RREF 형태 ($\text{rank}=2$)

**$\ker(T)$:** $x_3=t$이면 $x_1=-t,\ x_2=t$

$$\boxed{\ker(T)\ \text{의 기저:}\ \{(-1,1,1)^T\}}$$

**$\text{Im}(T)$:** $\text{rank}=2=\dim(\mathbb{R}^2)$

$$\boxed{\text{Im}(T)=\mathbb{R}^2}$$

> **검증:** $1+2=3$ ✓

---

### 문제 13 풀이 — 핵공간 · 상공간 ②

$T(x_1,x_2,x_3,x_4)=(x_1+x_3,\ x_2-x_4,\ x_1+x_2-x_4)$

$$[T]=\begin{pmatrix}1&0&1&0\\0&1&0&-1\\1&1&0&-1\end{pmatrix}$$

$R_3\leftarrow R_3-R_1=(0,1,-1,-1)$, $R_3\leftarrow R_3-R_2=(0,0,-1,0)$

$R_3\leftarrow-R_3=(0,0,1,0)$, $R_1\leftarrow R_1-R_3=(1,0,0,0)$

$$\text{RREF}=\begin{pmatrix}1&0&0&0\\0&1&0&-1\\0&0&1&0\end{pmatrix},\quad\text{rank}=3$$

**$\ker(T)$:** $x_4=t$이면 $x_1=0,\ x_2=t,\ x_3=0$

$$\boxed{\ker(T)\ \text{의 기저:}\ \{(0,1,0,1)^T\}}$$

**$\text{Im}(T)$:** $\text{rank}=3=\dim(\mathbb{R}^3)$

$$\boxed{\text{Im}(T)=\mathbb{R}^3}$$

> **검증:** $1+3=4$ ✓

---

## 🗂️ 12주차

### 문제 14 풀이 — 행렬 표현

$T(x,y)=(2x+y,\ x-y)$, $B_1=\{(1,1),(0,1)\}$, $B_2=\{(1,0),(0,1)\}$

**1열:** $T(1,1)=(3,0)$ $\to$ $B_2$ 좌표: $(3,0)^T$

**2열:** $T(0,1)=(1,-1)$ $\to$ $B_2$ 좌표: $(1,-1)^T$

$$\boxed{[T]^{B_2}_{B_1}=\begin{pmatrix}3&1\\0&-1\end{pmatrix}}$$

---

### 문제 15 풀이 — 좌표 벡터

$B=\{(1,0),(1,1)\}$, $\mathbf{v}=(3,2)$

$$c_1(1,0)+c_2(1,1)=(3,2)\implies c_2=2,\ c_1+c_2=3\implies c_1=1$$

$$\boxed{[\mathbf{v}]_B=\begin{pmatrix}1\\2\end{pmatrix}}$$

> **검증:** $1\cdot(1,0)+2\cdot(1,1)=(3,2)$ ✓

---

### 문제 16 풀이 — 추이 행렬

$B_1=\{(1,2),(0,1)\}$, $B_2=\{(1,0),(1,1)\}$

**1열:** $(1,2)$을 $B_2$로. $c_1(1,0)+c_2(1,1)=(1,2)$

$c_1+c_2=1,\ c_2=2\implies c_1=-1$ $\to$ $(-1,2)^T$

**2열:** $(0,1)$을 $B_2$로. $c_1(1,0)+c_2(1,1)=(0,1)$

$c_1+c_2=0,\ c_2=1\implies c_1=-1$ $\to$ $(-1,1)^T$

$$\boxed{P_{B_1\to B_2}=\begin{pmatrix}-1&-1\\2&1\end{pmatrix}}$$

---

## 🗂️ 13주차

### 문제 17 풀이 — 고유값 · 고유벡터 · 스펙트럼

$$A=\begin{pmatrix}2&3\\0&5\end{pmatrix}$$

**상삼각 행렬** → 고유값은 대각 원소:

$$\boxed{\lambda_1=2,\quad\lambda_2=5,\qquad\sigma(A)=\{2,5\}}$$

$\lambda_1=2$: $(A-2I)=\begin{pmatrix}0&3\\0&3\end{pmatrix}\to\begin{pmatrix}0&1\\0&0\end{pmatrix}\implies x_2=0,\ x_1=t\implies(1,0)^T$

$\lambda_2=5$: $(A-5I)=\begin{pmatrix}-3&3\\0&0\end{pmatrix}\to\begin{pmatrix}1&-1\\0&0\end{pmatrix}\implies x_1=x_2\implies(1,1)^T$

---

### 문제 18 풀이 — 대각화

$$\boxed{P=\begin{pmatrix}1&1\\0&1\end{pmatrix},\qquad D=\begin{pmatrix}2&0\\0&5\end{pmatrix}}$$

$\det(P)=1$

$$\boxed{P^{-1}=\begin{pmatrix}1&-1\\0&1\end{pmatrix}}$$

> **검증:** $PDP^{-1}=\begin{pmatrix}2&5\\0&5\end{pmatrix}\begin{pmatrix}1&-1\\0&1\end{pmatrix}=\begin{pmatrix}2&3\\0&5\end{pmatrix}=A$ ✓

---

### 문제 19 풀이 — 3×3 고유값 · 고유벡터 / 대각화 가능 여부

$$A=\begin{pmatrix}3&0&0\\2&3&0\\1&2&2\end{pmatrix}$$

**하삼각 행렬** → $\lambda=3$ (대수적 중복도 2), $\lambda=2$ (대수적 중복도 1)

$$\boxed{\sigma(A)=\{2,3\}}$$

$\lambda=2$: $(A-2I)x=\mathbf{0}$

$$\begin{pmatrix}1&0&0\\2&1&0\\1&2&0\end{pmatrix}\xrightarrow{R_2-2R_1,\ R_3-R_1}\begin{pmatrix}1&0&0\\0&1&0\\0&2&0\end{pmatrix}\xrightarrow{R_3-2R_2}\begin{pmatrix}1&0&0\\0&1&0\\0&0&0\end{pmatrix}$$

$x_3=t,\ x_1=0,\ x_2=0\implies(0,0,1)^T$

$\lambda=3$: $(A-3I)x=\mathbf{0}$

$$\begin{pmatrix}0&0&0\\2&0&0\\1&2&-1\end{pmatrix}\xrightarrow{R_1\leftrightarrow R_2}\begin{pmatrix}2&0&0\\0&0&0\\1&2&-1\end{pmatrix}$$

$2R_3-R_1=(0,4,-2)$

$$\xrightarrow{\text{RREF}}\begin{pmatrix}1&0&0\\0&2&-1\\0&0&0\end{pmatrix}$$

$x_1=0,\ 2x_2=x_3$이므로 $x_2=t\implies x_3=2t\implies(0,1,2)^T$

기하적 중복도 $=1<$ 대수적 중복도 $=2$

$$\boxed{A\text{는 대각화 불가능하다.}}$$

---

### 문제 20 풀이 — 대각화 가능 여부 판별 및 대각화

$$B=\begin{pmatrix}3&0&0\\0&3&0\\1&2&4\end{pmatrix}$$

**하삼각 행렬** → $\lambda=3$ (대수적 중복도 2), $\lambda=4$ (대수적 중복도 1)

$$\sigma(B)=\{3,4\}$$

$\lambda=4$: $(B-4I)x=\mathbf{0}$

$$\begin{pmatrix}-1&0&0\\0&-1&0\\1&2&0\end{pmatrix}\xrightarrow{\text{RREF}}\begin{pmatrix}1&0&0\\0&1&0\\0&0&0\end{pmatrix}\implies x_3=t\implies(0,0,1)^T$$

$\lambda=3$: $(B-3I)x=\mathbf{0}$

$$\begin{pmatrix}0&0&0\\0&0&0\\1&2&1\end{pmatrix}\implies x_1+2x_2+x_3=0$$

자유변수 $x_1=s,\ x_2=t\implies x_3=-s-2t$

기저: $\{(1,0,-1)^T,\ (0,1,-2)^T\}$

기하적 중복도 $=2=$ 대수적 중복도 $\checkmark$

$$\boxed{B\text{는 대각화 가능하다.}}$$

$$\boxed{P=\begin{pmatrix}1&0&0\\0&1&0\\-1&-2&1\end{pmatrix},\quad D=\begin{pmatrix}3&0&0\\0&3&0\\0&0&4\end{pmatrix},\quad P^{-1}=\begin{pmatrix}1&0&0\\0&1&0\\1&2&1\end{pmatrix}}$$

> **검증 (3행):** $PD$의 3행 $=(-3,-6,4)$, $(-3,-6,4)\cdot P^{-1}$의 3행 $=(1,2,4)=B$의 3행 ✓
