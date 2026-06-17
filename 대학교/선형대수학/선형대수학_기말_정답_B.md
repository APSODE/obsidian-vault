# 📗 선형대수학 기말고사 정답 및 풀이 — Set B (1 ~ 20번)

> 📄 문제: `선형대수학_기말_연습문제_B.md`

---

## 🗂️ 8주차

### 문제 1 풀이

$$A = \begin{pmatrix}1&3&2&1\\2&6&5&4\\1&3&3&3\end{pmatrix}$$

**행 축소:**

$$R_2\leftarrow R_2-2R_1,\quad R_3\leftarrow R_3-R_1 \implies \begin{pmatrix}1&3&2&1\\0&0&1&2\\0&0&1&2\end{pmatrix}$$

$$R_3\leftarrow R_3-R_2 \implies \begin{pmatrix}1&3&2&1\\0&0&1&2\\0&0&0&0\end{pmatrix}$$

$$R_1\leftarrow R_1-2R_2 \implies \text{RREF}=\begin{pmatrix}1&3&0&-3\\0&0&1&2\\0&0&0&0\end{pmatrix}$$

$$\boxed{\text{rank}(A)=2}$$

**행공간 기저:** $\{(1,3,0,-3),\ (0,0,1,2)\}$

**열공간 기저** (원래 $A$의 1열, 3열):

$$\left\{\begin{pmatrix}1\\2\\1\end{pmatrix},\ \begin{pmatrix}2\\5\\3\end{pmatrix}\right\}$$

**영공간 기저:** 자유변수 $x_2=s,\ x_4=t$이면 $x_1=-3s+3t,\ x_3=-2t$

$$\left\{(-3,1,0,0)^T,\ (3,0,-2,1)^T\right\}$$

---

### 문제 2 풀이

$$B = \begin{pmatrix}1&2&1\\2&4&2\\1&3&2\\3&7&4\end{pmatrix}$$

**행 축소:**

$R_2-2R_1=(0,0,0)$, $R_3-R_1=(0,1,1)$, $R_4-3R_1=(0,1,1)$

$R_4-R_3(\text{new})=(0,0,0)$, $R_1-2R_3(\text{new})\to(1,0,-1)$

$$\text{RREF}=\begin{pmatrix}1&0&-1\\0&1&1\\0&0&0\\0&0&0\end{pmatrix}$$

$$\boxed{\text{rank}(B)=2}$$

**행공간 기저:** $\{(1,0,-1),\ (0,1,1)\}$

**열공간 기저** (원래 $B$의 1열, 2열):

$$\left\{\begin{pmatrix}1\\2\\1\\3\end{pmatrix},\ \begin{pmatrix}2\\4\\3\\7\end{pmatrix}\right\}$$

**영공간 기저:** $x_3=t$이면 $x_1=t,\ x_2=-t$

$$\left\{(1,-1,1)^T\right\}$$

---

### 문제 3 풀이

$$C = \begin{pmatrix}1&-1&2&3\\2&-2&5&7\\-1&1&1&1\end{pmatrix}$$

**행 축소:**

$R_2-2R_1=(0,0,1,1)$, $R_3+R_1=(0,0,3,4)$

$R_3-3R_2(\text{new})=(0,0,0,1)$

상태: $\begin{pmatrix}1&-1&2&3\\0&0&1&1\\0&0&0&1\end{pmatrix}$

$R_2\leftarrow R_2-R_3$, $R_1\leftarrow R_1-2R_2-3R_3$

$$\text{RREF}=\begin{pmatrix}1&-1&0&0\\0&0&1&0\\0&0&0&1\end{pmatrix}$$

$$\boxed{\text{rank}(C)=3}$$

**행공간 기저:** $\{(1,-1,0,0),\ (0,0,1,0),\ (0,0,0,1)\}$

**열공간 기저** (원래 $C$의 1열, 3열, 4열):

$$\left\{\begin{pmatrix}1\\2\\-1\end{pmatrix},\ \begin{pmatrix}2\\5\\1\end{pmatrix},\ \begin{pmatrix}3\\7\\1\end{pmatrix}\right\}$$

**영공간 기저:** $x_2=t$이면 $x_1=t,\ x_3=0,\ x_4=0$

$$\left\{(1,1,0,0)^T\right\}$$

> **검증:** $3+1=4$ ✓

---

## 🗂️ 9주차

### 문제 4 풀이 — Norm

$\langle\mathbf{u},\mathbf{v}\rangle=2u_1v_1+5u_2v_2$, $\mathbf{w}=(3,1)$

$$\|\mathbf{w}\|=\sqrt{2\cdot9+5\cdot1}=\sqrt{18+5}=\boxed{\sqrt{23}}$$

---

### 문제 5 풀이 — Distance

$\mathbf{u}=(0,2),\ \mathbf{v}=(2,1)$

$$\mathbf{u}-\mathbf{v}=(-2,1),\quad d=\sqrt{2\cdot4+5\cdot1}=\sqrt{8+5}=\boxed{\sqrt{13}}$$

---

## 🗂️ 10주차

### 문제 6 풀이 — 그람-슈미트

$\mathbf{v}_1=(1,-1,0),\ \mathbf{v}_2=(2,0,1)$

**Step 1.** $\mathbf{u}_1=(1,-1,0),\ \|\mathbf{u}_1\|=\sqrt{2},\ \mathbf{e}_1=\dfrac{1}{\sqrt{2}}(1,-1,0)$

**Step 2.**

$$\text{proj}_{\mathbf{u}_1}\mathbf{v}_2=\frac{\langle\mathbf{v}_2,\mathbf{u}_1\rangle}{\|\mathbf{u}_1\|^2}\mathbf{u}_1=\frac{2}{2}(1,-1,0)=(1,-1,0)$$

$$\mathbf{u}_2=(2,0,1)-(1,-1,0)=(1,1,1),\quad\|\mathbf{u}_2\|=\sqrt{3},\quad\mathbf{e}_2=\frac{1}{\sqrt{3}}(1,1,1)$$

$$\boxed{\left\{\mathbf{e}_1=\frac{1}{\sqrt{2}}(1,-1,0),\quad\mathbf{e}_2=\frac{1}{\sqrt{3}}(1,1,1)\right\}}$$

> **검증:** $\langle\mathbf{e}_1,\mathbf{e}_2\rangle=\frac{1}{\sqrt{6}}(1-1+0)=0$ ✓

---

### 문제 7 풀이 — 직교 여공간

$\mathbf{x}=(x_1,x_2,x_3)\in W^\perp$ 조건:

$$x_1+2x_2+x_3=0,\qquad x_2-x_3=0\implies x_2=x_3$$

대입: $x_1+3x_3=0\implies x_1=-3x_3$

$$\boxed{W^\perp\ \text{의 기저:}\ \{(-3,1,1)\}}$$

---

### 문제 8 풀이 — 직교 분해 ①

$W=\text{span}\{(1,2,0)\},\ \mathbf{v}=(3,1,-1)$

$$\mathbf{w}=\frac{\langle\mathbf{v},(1,2,0)\rangle}{\|(1,2,0)\|^2}(1,2,0)=\frac{3+2}{5}(1,2,0)=(1,2,0)$$

$$\mathbf{w}^\perp=(3,1,-1)-(1,2,0)=(2,-1,-1)$$

$$\boxed{(3,1,-1)=\underbrace{(1,2,0)}_{\in W}+\underbrace{(2,-1,-1)}_{\in W^\perp}}$$

> **검증:** $\langle(2,-1,-1),(1,2,0)\rangle=2-2+0=0$ ✓

---

### 문제 9 풀이 — 직교 분해 ②

$W=\text{span}\{(1,1,1),(1,-1,0)\}$, $\mathbf{v}=(0,0,3)$

먼저 직교 확인: $\langle(1,1,1),(1,-1,0)\rangle=1-1+0=0$ ✓

$$\text{proj}_1=\frac{\langle\mathbf{v},(1,1,1)\rangle}{3}(1,1,1)=\frac{3}{3}(1,1,1)=(1,1,1)$$

$$\text{proj}_2=\frac{\langle\mathbf{v},(1,-1,0)\rangle}{2}(1,-1,0)=\frac{0}{2}(1,-1,0)=\mathbf{0}$$

$$\mathbf{w}=(1,1,1),\quad\mathbf{w}^\perp=(0,0,3)-(1,1,1)=(-1,-1,2)$$

$$\boxed{(0,0,3)=\underbrace{(1,1,1)}_{\in W}+\underbrace{(-1,-1,2)}_{\in W^\perp}}$$

> **검증:** $\langle(-1,-1,2),(1,1,1)\rangle=-1-1+2=0$ ✓, $\langle(-1,-1,2),(1,-1,0)\rangle=-1+1=0$ ✓

---

## 🗂️ 11주차

### 문제 10 풀이 — 선형사상 증명

$T(x,y,z)=(x-y+2z,\ 2x+y-z)$

**① 덧셈 보존:**

$$T(\mathbf{u}+\mathbf{v})=\bigl((x_1+x_2)-(y_1+y_2)+2(z_1+z_2),\ 2(x_1+x_2)+(y_1+y_2)-(z_1+z_2)\bigr)=T(\mathbf{u})+T(\mathbf{v})\ \checkmark$$

**② 스칼라곱 보존:**

$$T(c\mathbf{u})=(cx-cy+2cz,\ 2cx+cy-cz)=c(x-y+2z,\ 2x+y-z)=cT(\mathbf{u})\ \checkmark$$

$\therefore T$는 선형사상이다. $\blacksquare$

---

### 문제 11 풀이 — 선형 아님 증명

$T(x,y)=(x+y,\ xy)$

**스칼라곱 위반:**

$$T(c\cdot(1,1))=T(c,c)=(2c,\ c^2)$$
$$cT(1,1)=c(2,1)=(2c,\ c)$$

$c=2$이면 $(4,4)\neq(4,2)$ $\implies$ $T$는 선형사상이 아니다. $\blacksquare$

---

### 문제 12 풀이 — 핵공간 · 상공간 ①

$T(x,y,z)=(x+y,\ y+z,\ x-z)$

$$[T]=\begin{pmatrix}1&1&0\\0&1&1\\1&0&-1\end{pmatrix}$$

$R_3\leftarrow R_3-R_1=(0,-1,-1)$, $R_2+R_3(\text{new})=(0,0,0)$

$$\text{RREF}=\begin{pmatrix}1&0&-1\\0&1&1\\0&0&0\end{pmatrix},\quad\text{rank}=2$$

**$\ker(T)$:** $x_3=t$이면 $x_1=t,\ x_2=-t$

$$\boxed{\ker(T)\ \text{의 기저:}\ \{(1,-1,1)^T\}}$$

**$\text{Im}(T)$:** 피벗 열 1, 2 (원래 행렬의 1열, 2열)

$$\boxed{\text{Im}(T)=\text{span}\left\{\begin{pmatrix}1\\0\\1\end{pmatrix},\ \begin{pmatrix}1\\1\\0\end{pmatrix}\right\}}$$

> **검증:** $1+2=3$ ✓

---

### 문제 13 풀이 — 핵공간 · 상공간 ②

$T(x_1,x_2,x_3,x_4)=(x_1+x_2+x_3,\ x_2+x_3+x_4)$

$$[T]=\begin{pmatrix}1&1&1&0\\0&1&1&1\end{pmatrix}$$

$R_1\leftarrow R_1-R_2=(1,0,0,-1)$

$$\text{RREF}=\begin{pmatrix}1&0&0&-1\\0&1&1&1\end{pmatrix},\quad\text{rank}=2$$

**$\ker(T)$:** 자유변수 $x_3=s,\ x_4=t$이면 $x_2=-s-t,\ x_1=t$

$$\boxed{\ker(T)\ \text{의 기저:}\ \{(0,-1,1,0)^T,\ (1,-1,0,1)^T\}}$$

**$\text{Im}(T)$:** $\text{rank}=2=\dim(\mathbb{R}^2)$

$$\boxed{\text{Im}(T)=\mathbb{R}^2}$$

> **검증:** $2+2=4$ ✓

---

## 🗂️ 12주차

### 문제 14 풀이 — 행렬 표현

$T(x,y)=(x-y,\ 2y)$, $B_1=\{(1,0),(0,1)\}$, $B_2=\{(1,2),(0,1)\}$

**1열:** $T(1,0)=(1,0)$. $c_1(1,2)+c_2(0,1)=(1,0)$: $c_1=1,\ c_2=-2$ $\to$ $(1,-2)^T$

**2열:** $T(0,1)=(-1,2)$. $c_1(1,2)+c_2(0,1)=(-1,2)$: $c_1=-1,\ c_2=4$ $\to$ $(-1,4)^T$

$$\boxed{[T]^{B_2}_{B_1}=\begin{pmatrix}1&-1\\-2&4\end{pmatrix}}$$

---

### 문제 15 풀이 — 좌표 벡터

$B=\{(2,1),(1,3)\}$, $\mathbf{v}=(5,5)$

$$\begin{cases}2c_1+c_2=5\\c_1+3c_2=5\end{cases}\implies 5c_2=5\implies c_2=1,\ c_1=2$$

$$\boxed{[\mathbf{v}]_B=\begin{pmatrix}2\\1\end{pmatrix}}$$

> **검증:** $2(2,1)+1(1,3)=(5,5)$ ✓

---

### 문제 16 풀이 — 추이 행렬

$B_1=\{(1,0),(0,1)\}$, $B_2=\{(1,2),(1,3)\}$

**1열:** $(1,0)$을 $B_2$로 표현: $c_1(1,2)+c_2(1,3)=(1,0)$

$c_1+c_2=1,\ 2c_1+3c_2=0 \implies c_2=-2,\ c_1=3$

**2열:** $(0,1)$을 $B_2$로 표현: $c_1(1,2)+c_2(1,3)=(0,1)$

$c_1+c_2=0,\ 2c_1+3c_2=1 \implies c_2=1,\ c_1=-1$

$$\boxed{P_{B_1\to B_2}=\begin{pmatrix}3&-1\\-2&1\end{pmatrix}}$$

---

## 🗂️ 13주차

### 문제 17 풀이 — 고유값 · 고유벡터 · 스펙트럼

$$A=\begin{pmatrix}-1&2\\-3&4\end{pmatrix}$$

**특성 방정식:**

$$\det(A-\lambda I)=(-1-\lambda)(4-\lambda)+6=\lambda^2-3\lambda+2=(\lambda-1)(\lambda-2)=0$$

$$\boxed{\lambda_1=1,\quad\lambda_2=2,\qquad\sigma(A)=\{1,2\}}$$

$\lambda_1=1$: $\begin{pmatrix}-2&2\\-3&3\end{pmatrix}\to\begin{pmatrix}1&-1\\0&0\end{pmatrix}$ $\implies$ $(1,1)^T$

$\lambda_2=2$: $\begin{pmatrix}-3&2\\-3&2\end{pmatrix}\to\begin{pmatrix}3&-2\\0&0\end{pmatrix}$ $\implies$ $(2,3)^T$

---

### 문제 18 풀이 — 대각화

$$\boxed{P=\begin{pmatrix}1&2\\1&3\end{pmatrix},\qquad D=\begin{pmatrix}1&0\\0&2\end{pmatrix}}$$

$\det(P)=3-2=1$

$$\boxed{P^{-1}=\begin{pmatrix}3&-2\\-1&1\end{pmatrix}}$$

> **검증:** $PDP^{-1}=\begin{pmatrix}1&4\\1&6\end{pmatrix}\begin{pmatrix}3&-2\\-1&1\end{pmatrix}=\begin{pmatrix}-1&2\\-3&4\end{pmatrix}=A$ ✓

---

### 문제 19 풀이 — 고유값 · 고유벡터 · 스펙트럼 / 대각화 가능 여부

$$A=\begin{pmatrix}2&1&0\\0&2&1\\0&0&3\end{pmatrix}$$

**상삼각 행렬** $\implies$ $\lambda=2$ (대수적 중복도 2), $\lambda=3$ (대수적 중복도 1)

$$\boxed{\sigma(A)=\{2,3\}}$$

$\lambda=3$: $(A-3I)x=\mathbf{0}$

$$\begin{pmatrix}-1&1&0\\0&-1&1\\0&0&0\end{pmatrix}\xrightarrow{\text{RREF}}\begin{pmatrix}1&0&-1\\0&1&-1\\0&0&0\end{pmatrix}\implies x_3=t,\ x_2=t,\ x_1=t\implies(1,1,1)^T$$

$\lambda=2$: $(A-2I)x=\mathbf{0}$

$$\begin{pmatrix}0&1&0\\0&0&1\\0&0&1\end{pmatrix}\xrightarrow{R_3-R_2}\begin{pmatrix}0&1&0\\0&0&1\\0&0&0\end{pmatrix}\implies x_1=t,\ x_2=0,\ x_3=0\implies(1,0,0)^T$$

기하적 중복도 $=1<$ 대수적 중복도 $=2$

$$\boxed{A\text{는 대각화 불가능하다.}}$$

---

### 문제 20 풀이 — 대각화 가능 여부

$$B=\begin{pmatrix}1&0&0\\0&1&0\\1&1&2\end{pmatrix}$$

**하삼각 행렬** $\implies$ $\lambda=1$ (대수적 중복도 2), $\lambda=2$ (대수적 중복도 1)

$\lambda=2$: $\begin{pmatrix}-1&0&0\\0&-1&0\\1&1&0\end{pmatrix}\xrightarrow{\text{RREF}}\begin{pmatrix}1&0&0\\0&1&0\\0&0&0\end{pmatrix}\implies(0,0,1)^T$

$\lambda=1$: $\begin{pmatrix}0&0&0\\0&0&0\\1&1&1\end{pmatrix}\implies x_3=-(x_1+x_2)$

$\implies$ 기저: $\{(1,0,-1)^T,\ (0,1,-1)^T\}$ (기하적 중복도 $=2=$ 대수적 중복도 ✓)

$$\boxed{B\text{는 대각화 가능하다.}}$$

$$\boxed{P=\begin{pmatrix}1&0&0\\0&1&0\\-1&-1&1\end{pmatrix},\quad D=\begin{pmatrix}1&0&0\\0&1&0\\0&0&2\end{pmatrix},\quad P^{-1}=\begin{pmatrix}1&0&0\\0&1&0\\1&1&1\end{pmatrix}}$$

> **검증:** $PDP^{-1}$ 의 3행 $= (-1,-1,1)\cdot\text{diag}(1,1,2)\cdot P^{-1} = (1,1,2)$ ✓
