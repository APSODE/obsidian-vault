# 📗 선형대수학 기말고사 정답 및 풀이 — Set C (1 ~ 20번)

> 📄 문제: `선형대수학_기말_연습문제_C.md`

---

## 🗂️ 8주차

### 문제 1 풀이

$$A=\begin{pmatrix}1&0&2&-1\\2&1&5&0\\0&1&1&2\end{pmatrix}$$

**행 축소:**

$$R_2\leftarrow R_2-2R_1\to(0,1,1,2)=R_3 \implies R_3-R_2=\mathbf{0}$$

$$\text{RREF}=\begin{pmatrix}1&0&2&-1\\0&1&1&2\\0&0&0&0\end{pmatrix}$$

$$\boxed{\text{rank}(A)=2}$$

**행공간 기저:** $\{(1,0,2,-1),\ (0,1,1,2)\}$

**열공간 기저** (원래 $A$의 1열, 2열):

$$\left\{\begin{pmatrix}1\\2\\0\end{pmatrix},\ \begin{pmatrix}0\\1\\1\end{pmatrix}\right\}$$

**영공간 기저:** 자유변수 $x_3=s,\ x_4=t$이면 $x_1=-2s+t,\ x_2=-s-2t$

$$\left\{(-2,-1,1,0)^T,\ (1,-2,0,1)^T\right\}$$

---

### 문제 2 풀이

$$B=\begin{pmatrix}2&0&4\\1&1&3\\3&1&7\\0&2&2\end{pmatrix}$$

**행 축소** ($R_1\leftrightarrow R_2$ 후):

$$R_2\leftarrow R_2-2R_1\to(0,-2,-2),\quad R_3\leftarrow R_3-3R_1\to(0,-2,-2)$$

$$R_3-R_2=(0,0,0),\quad R_4=(0,2,2)\to R_4+R_2=(0,0,0)$$

$$R_2\leftarrow-R_2\to(0,2,2)/2\to(0,1,1),\quad R_1\leftarrow R_1-R_2\to(1,0,2)$$

$$\text{RREF}=\begin{pmatrix}1&0&2\\0&1&1\\0&0&0\\0&0&0\end{pmatrix}$$

$$\boxed{\text{rank}(B)=2}$$

**행공간 기저:** $\{(1,0,2),\ (0,1,1)\}$

**열공간 기저** (원래 $B$의 1열, 2열):

$$\left\{\begin{pmatrix}2\\1\\3\\0\end{pmatrix},\ \begin{pmatrix}0\\1\\1\\2\end{pmatrix}\right\}$$

**영공간 기저:** $x_3=t$이면 $x_1=-2t,\ x_2=-t$

$$\left\{(-2,-1,1)^T\right\}$$

---

### 문제 3 풀이

$$C=\begin{pmatrix}1&0&0&2\\0&1&0&-1\\1&1&1&4\\2&-1&1&8\end{pmatrix}$$

**행 축소:**

$$R_3\leftarrow R_3-R_1-R_2\to(0,0,1,3),\quad R_4\leftarrow R_4-2R_1+R_2\to(0,0,1,3)$$

$$R_4\leftarrow R_4-R_3=\mathbf{0}$$

$$\text{RREF}=\begin{pmatrix}1&0&0&2\\0&1&0&-1\\0&0&1&3\\0&0&0&0\end{pmatrix}$$

$$\boxed{\text{rank}(C)=3}$$

**행공간 기저:** $\{(1,0,0,2),\ (0,1,0,-1),\ (0,0,1,3)\}$

**열공간 기저** (원래 $C$의 1열, 2열, 3열):

$$\left\{\begin{pmatrix}1\\0\\1\\2\end{pmatrix},\ \begin{pmatrix}0\\1\\1\\-1\end{pmatrix},\ \begin{pmatrix}0\\0\\1\\1\end{pmatrix}\right\}$$

**영공간 기저:** $x_4=t$이면 $x_1=-2t,\ x_2=t,\ x_3=-3t$

$$\left\{(-2,1,-3,1)^T\right\}$$

> **검증:** $3+1=4$ ✓

---

## 🗂️ 9주차

### 문제 4 풀이 — Norm

$\langle\mathbf{u},\mathbf{v}\rangle=u_1v_1+2u_2v_2$, $\mathbf{w}=(1,3)$

$$\|\mathbf{w}\|=\sqrt{1\cdot1+2\cdot9}=\sqrt{1+18}=\boxed{\sqrt{19}}$$

---

### 문제 5 풀이 — Distance

$\mathbf{u}=(2,1),\ \mathbf{v}=(0,-1)$

$$\mathbf{u}-\mathbf{v}=(2,2),\quad d=\sqrt{1\cdot4+2\cdot4}=\sqrt{4+8}=\sqrt{12}=\boxed{2\sqrt{3}}$$

---

## 🗂️ 10주차

### 문제 6 풀이 — 그람-슈미트

$\mathbf{v}_1=(1,1,0),\ \mathbf{v}_2=(0,1,1)$

**Step 1.** $\mathbf{u}_1=(1,1,0),\ \|\mathbf{u}_1\|=\sqrt{2},\ \mathbf{e}_1=\dfrac{1}{\sqrt{2}}(1,1,0)$

**Step 2.**

$$\text{proj}=\frac{\langle(0,1,1),(1,1,0)\rangle}{2}(1,1,0)=\frac{1}{2}(1,1,0)=\left(\frac{1}{2},\frac{1}{2},0\right)$$

$$\mathbf{u}_2=\left(-\frac{1}{2},\frac{1}{2},1\right),\quad\|\mathbf{u}_2\|^2=\frac{1}{4}+\frac{1}{4}+1=\frac{3}{2},\quad\|\mathbf{u}_2\|=\frac{\sqrt{6}}{2}$$

$$\mathbf{e}_2=\frac{2}{\sqrt{6}}\left(-\frac{1}{2},\frac{1}{2},1\right)=\frac{1}{\sqrt{6}}(-1,1,2)$$

$$\boxed{\left\{\mathbf{e}_1=\frac{1}{\sqrt{2}}(1,1,0),\quad\mathbf{e}_2=\frac{1}{\sqrt{6}}(-1,1,2)\right\}}$$

> **검증:** $\langle\mathbf{e}_1,\mathbf{e}_2\rangle=\frac{1}{\sqrt{12}}(-1+1+0)=0$ ✓

---

### 문제 7 풀이 — 직교 여공간

$\mathbf{x}\in W^\perp$ 조건:

$$\langle\mathbf{x},(2,-1,0)\rangle=2x_1-x_2=0\implies x_2=2x_1$$
$$\langle\mathbf{x},(1,0,1)\rangle=x_1+x_3=0\implies x_3=-x_1$$

$x_1=t$이면 $x_2=2t,\ x_3=-t$

$$\boxed{W^\perp\ \text{의 기저:}\ \{(1,2,-1)\}}$$

> **검증:** $\langle(1,2,-1),(2,-1,0)\rangle=2-2+0=0$ ✓, $\langle(1,2,-1),(1,0,1)\rangle=1+0-1=0$ ✓

---

### 문제 8 풀이 — 직교 분해 ①

$W=\text{span}\{(1,1,1)\},\ \mathbf{v}=(5,2,-1)$

$$\mathbf{w}=\frac{\langle\mathbf{v},(1,1,1)\rangle}{\|(1,1,1)\|^2}(1,1,1)=\frac{5+2-1}{3}(1,1,1)=2(1,1,1)=(2,2,2)$$

$$\mathbf{w}^\perp=(5,2,-1)-(2,2,2)=(3,0,-3)$$

$$\boxed{(5,2,-1)=\underbrace{(2,2,2)}_{\in W}+\underbrace{(3,0,-3)}_{\in W^\perp}}$$

> **검증:** $\langle(3,0,-3),(1,1,1)\rangle=3+0-3=0$ ✓

---

### 문제 9 풀이 — 직교 분해 ②

$W=\text{span}\{(1,1,0),(0,0,1)\}$, $\mathbf{v}=(3,1,4)$

직교 확인: $\langle(1,1,0),(0,0,1)\rangle=0$ ✓

$$\text{proj}_1=\frac{\langle\mathbf{v},(1,1,0)\rangle}{\|(1,1,0)\|^2}(1,1,0)=\frac{3+1}{2}(1,1,0)=2(1,1,0)=(2,2,0)$$

$$\text{proj}_2=\frac{\langle\mathbf{v},(0,0,1)\rangle}{\|(0,0,1)\|^2}(0,0,1)=4(0,0,1)=(0,0,4)$$

$$\mathbf{w}=(2,2,4),\quad\mathbf{w}^\perp=(3,1,4)-(2,2,4)=(1,-1,0)$$

$$\boxed{(3,1,4)=\underbrace{(2,2,4)}_{\in W}+\underbrace{(1,-1,0)}_{\in W^\perp}}$$

> **검증:** $\langle(1,-1,0),(1,1,0)\rangle=1-1=0$ ✓, $\langle(1,-1,0),(0,0,1)\rangle=0$ ✓

---

## 🗂️ 11주차

### 문제 10 풀이 — 선형사상 증명

$T(x,y)=(x+y,\ 2x-y,\ x)$

**① 덧셈 보존:**

$$T(\mathbf{u}+\mathbf{v})=\bigl((x_1+x_2)+(y_1+y_2),\ 2(x_1+x_2)-(y_1+y_2),\ (x_1+x_2)\bigr)=T(\mathbf{u})+T(\mathbf{v})\ \checkmark$$

**② 스칼라곱 보존:**

$$T(c\mathbf{u})=(cx+cy,\ 2cx-cy,\ cx)=c(x+y,\ 2x-y,\ x)=cT(\mathbf{u})\ \checkmark$$

$\therefore T$는 선형사상이다. $\blacksquare$

---

### 문제 11 풀이 — 선형 아님 증명

$T(x,y)=(x+1,\ y)$

**$T(\mathbf{0})\neq\mathbf{0}$ 이면 비선형:**

$$T(0,0)=(0+1,\ 0)=(1,0)\neq(0,0)$$

선형사상은 반드시 $T(\mathbf{0})=\mathbf{0}$을 만족해야 하므로 $T$는 선형사상이 아니다. $\blacksquare$

---

### 문제 12 풀이 — 핵공간 · 상공간 ①

$T(x,y,z)=(x+y+z,\ x-y+z)$

$$[T]=\begin{pmatrix}1&1&1\\1&-1&1\end{pmatrix}$$

$R_2\leftarrow R_2-R_1=(0,-2,0)\to R_2/(-2)=(0,1,0)$, $R_1\leftarrow R_1-R_2=(1,0,1)$

$$\text{RREF}=\begin{pmatrix}1&0&1\\0&1&0\end{pmatrix},\quad\text{rank}=2$$

**$\ker(T)$:** $x_3=t$이면 $x_1=-t,\ x_2=0$

$$\boxed{\ker(T)\ \text{의 기저:}\ \{(-1,0,1)^T\}}$$

**$\text{Im}(T)$:** $\text{rank}=2=\dim(\mathbb{R}^2)$

$$\boxed{\text{Im}(T)=\mathbb{R}^2}$$

> **검증:** $1+2=3$ ✓

---

### 문제 13 풀이 — 핵공간 · 상공간 ②

$T(x_1,x_2,x_3,x_4)=(x_1+x_2,\ x_2-x_3,\ x_3+x_4)$

$$[T]=\begin{pmatrix}1&1&0&0\\0&1&-1&0\\0&0&1&1\end{pmatrix}$$

$R_1\leftarrow R_1-R_2$, $R_2\leftarrow R_2+R_3$, 이후 $R_1\leftarrow R_1-R_3$:

$$\text{RREF}=\begin{pmatrix}1&0&0&-1\\0&1&0&1\\0&0&1&1\end{pmatrix},\quad\text{rank}=3$$

**$\ker(T)$:** $x_4=t$이면 $x_3=-t,\ x_2=-t,\ x_1=t$

$$\boxed{\ker(T)\ \text{의 기저:}\ \{(1,-1,-1,1)^T\}}$$

**$\text{Im}(T)$:** $\text{rank}=3=\dim(\mathbb{R}^3)$

$$\boxed{\text{Im}(T)=\mathbb{R}^3}$$

> **검증:** $1+3=4$ ✓

---

## 🗂️ 12주차

### 문제 14 풀이 — 행렬 표현

$T(x,y)=(x+y,\ 2x-y)$, $B_1=\{(1,2),(3,4)\}$, $B_2=\{(1,0),(0,1)\}$

**1열:** $T(1,2)=(3,0)$ $\to$ $B_2$ 좌표: $(3,0)^T$

**2열:** $T(3,4)=(7,2)$ $\to$ $B_2$ 좌표: $(7,2)^T$

$$\boxed{[T]^{B_2}_{B_1}=\begin{pmatrix}3&7\\0&2\end{pmatrix}}$$

---

### 문제 15 풀이 — 좌표 벡터

$B=\{(1,1),(2,3)\}$, $\mathbf{v}=(4,6)$

$$\begin{cases}c_1+2c_2=4\\c_1+3c_2=6\end{cases}\implies c_2=2,\ c_1=0$$

$$\boxed{[\mathbf{v}]_B=\begin{pmatrix}0\\2\end{pmatrix}}$$

> **검증:** $0\cdot(1,1)+2\cdot(2,3)=(4,6)$ ✓

---

### 문제 16 풀이 — 추이 행렬

$B_1=\{(2,1),(1,0)\}$, $B_2=\{(1,2),(0,1)\}$

**1열:** $(2,1)$을 $B_2$로. $c_1(1,2)+c_2(0,1)=(2,1)$

$c_1=2,\ 2c_1+c_2=1\implies c_2=-3$ $\to$ $(2,-3)^T$

**2열:** $(1,0)$을 $B_2$로. $c_1(1,2)+c_2(0,1)=(1,0)$

$c_1=1,\ 2c_1+c_2=0\implies c_2=-2$ $\to$ $(1,-2)^T$

$$\boxed{P_{B_1\to B_2}=\begin{pmatrix}2&1\\-3&-2\end{pmatrix}}$$

---

## 🗂️ 13주차

### 문제 17 풀이 — 고유값 · 고유벡터 · 스펙트럼

$$A=\begin{pmatrix}4&-1\\2&1\end{pmatrix}$$

**특성 방정식:**

$$\det(A-\lambda I)=(4-\lambda)(1-\lambda)+2=\lambda^2-5\lambda+6=(\lambda-2)(\lambda-3)=0$$

$$\boxed{\lambda_1=2,\quad\lambda_2=3,\qquad\sigma(A)=\{2,3\}}$$

$\lambda_1=2$: $\begin{pmatrix}2&-1\\2&-1\end{pmatrix}\to\begin{pmatrix}2&-1\\0&0\end{pmatrix}\implies 2x_1=x_2\implies(1,2)^T$

$\lambda_2=3$: $\begin{pmatrix}1&-1\\2&-2\end{pmatrix}\to\begin{pmatrix}1&-1\\0&0\end{pmatrix}\implies x_1=x_2\implies(1,1)^T$

---

### 문제 18 풀이 — 대각화

$$\boxed{P=\begin{pmatrix}1&1\\2&1\end{pmatrix},\qquad D=\begin{pmatrix}2&0\\0&3\end{pmatrix}}$$

$\det(P)=1-2=-1$

$$\boxed{P^{-1}=\frac{1}{-1}\begin{pmatrix}1&-1\\-2&1\end{pmatrix}=\begin{pmatrix}-1&1\\2&-1\end{pmatrix}}$$

> **검증:** $PDP^{-1}=\begin{pmatrix}2&3\\4&3\end{pmatrix}\begin{pmatrix}-1&1\\2&-1\end{pmatrix}=\begin{pmatrix}4&-1\\2&1\end{pmatrix}=A$ ✓

---

### 문제 19 풀이 — 3×3 고유값 · 고유벡터 · 스펙트럼

$$A=\begin{pmatrix}2&0&0\\1&3&0\\1&0&4\end{pmatrix}$$

**하삼각 행렬** → 고유값은 대각 원소 (모두 상이):

$$\boxed{\lambda_1=2,\quad\lambda_2=3,\quad\lambda_3=4,\qquad\sigma(A)=\{2,3,4\}}$$

$\lambda_1=2$: $(A-2I)x=\mathbf{0}$

$$\begin{pmatrix}0&0&0\\1&1&0\\1&0&2\end{pmatrix}\xrightarrow{\text{RREF}}\begin{pmatrix}1&0&2\\0&1&-2\\0&0&0\end{pmatrix}\implies x_3=t,\ x_2=2t,\ x_1=-2t\implies(-2,2,1)^T$$

$\lambda_2=3$: $(A-3I)x=\mathbf{0}$

$$\begin{pmatrix}-1&0&0\\1&0&0\\1&0&1\end{pmatrix}\xrightarrow{\text{RREF}}\begin{pmatrix}1&0&0\\0&0&0\\0&0&1\end{pmatrix}\implies x_2=t,\ x_1=0,\ x_3=0\implies(0,1,0)^T$$

$\lambda_3=4$: $(A-4I)x=\mathbf{0}$

$$\begin{pmatrix}-2&0&0\\1&-1&0\\1&0&0\end{pmatrix}\xrightarrow{\text{RREF}}\begin{pmatrix}1&0&0\\0&1&0\\0&0&0\end{pmatrix}\implies x_3=t,\ x_1=0,\ x_2=0\implies(0,0,1)^T$$

| 고유값 | 고유벡터 |
|--------|---------|
| $\lambda_1=2$ | $(-2,2,1)^T$ |
| $\lambda_2=3$ | $(0,1,0)^T$ |
| $\lambda_3=4$ | $(0,0,1)^T$ |

> 3개의 상이한 고유값 → **대각화 가능**

$$P=\begin{pmatrix}-2&0&0\\2&1&0\\1&0&1\end{pmatrix},\quad D=\begin{pmatrix}2&0&0\\0&3&0\\0&0&4\end{pmatrix}$$

---

### 문제 20 풀이 — 대각화 가능 여부

$$A=\begin{pmatrix}1&2&0\\0&1&0\\0&0&3\end{pmatrix}$$

**상삼각 행렬** → $\lambda=1$ (대수적 중복도 2), $\lambda=3$ (대수적 중복도 1)

$\lambda=3$: $(A-3I)x=\mathbf{0}$

$$\begin{pmatrix}-2&2&0\\0&-2&0\\0&0&0\end{pmatrix}\xrightarrow{\text{RREF}}\begin{pmatrix}1&0&0\\0&1&0\\0&0&0\end{pmatrix}\implies x_3=t\implies(0,0,1)^T$$

$\lambda=1$: $(A-I)x=\mathbf{0}$

$$\begin{pmatrix}0&2&0\\0&0&0\\0&0&2\end{pmatrix}\xrightarrow{\text{RREF}}\begin{pmatrix}0&1&0\\0&0&1\\0&0&0\end{pmatrix}\implies x_2=0,\ x_3=0,\ x_1=t\implies(1,0,0)^T$$

기하적 중복도 $=1<$ 대수적 중복도 $=2$

$$\boxed{A\text{는 대각화 불가능하다.}}$$
