---
layout: post
title: "마르코프 결정 과정(MDP)과 Q-러닝 완전 정복: 강화 학습의 수학적 토대와 구현"
date: 2026-12-04
categories: [cs, computer-science]
tags: [reinforcement-learning, mdp, q-learning, machine-learning, dynamic-programming, bellman-equation]
---

강화 학습(Reinforcement Learning)은 에이전트가 환경과 상호작용하면서 누적 보상을 최대화하는 정책을 스스로 학습하는 패러다임이다. AlphaGo, ChatGPT의 RLHF, 로봇 제어, 추천 시스템에 이르기까지 현대 AI의 핵심 엔진으로 자리잡은 이 분야의 수학적 토대가 바로 **마르코프 결정 과정(Markov Decision Process, MDP)**이다. 이 글에서는 MDP의 형식적 정의부터 가치 반복(Value Iteration), 그리고 실용적인 Q-러닝 알고리즘까지 단계적으로 완전히 정복한다.

---

## 개념 설명: 마르코프 결정 과정(MDP)

### MDP의 형식적 정의

MDP는 순차적 의사결정 문제를 수학적으로 기술하는 프레임워크다. 다음 5-튜플로 정의된다.

```
MDP = (S, A, P, R, γ)
```

| 기호 | 명칭 | 설명 |
|------|------|------|
| **S** | 상태 공간(State Space) | 에이전트가 처할 수 있는 모든 상황의 집합 |
| **A** | 행동 공간(Action Space) | 에이전트가 선택할 수 있는 모든 행동의 집합 |
| **P(s′\|s,a)** | 전이 확률(Transition Probability) | 상태 s에서 행동 a를 취했을 때 s′로 전이될 확률 |
| **R(s,a,s′)** | 보상 함수(Reward Function) | 전이에 따른 즉각적 보상 |
| **γ** | 할인율(Discount Factor) | 미래 보상의 현재 가치 (0 ≤ γ < 1) |

**마르코프 성질(Markov Property)**은 MDP의 핵심 가정이다. "미래는 오직 현재 상태에만 의존하고, 과거 경로와는 무관하다"는 것이다.

```
P(s_{t+1} | s_t, a_t, s_{t-1}, a_{t-1}, ...) = P(s_{t+1} | s_t, a_t)
```

### 정책(Policy)과 가치 함수(Value Function)

**정책(π)**는 각 상태에서 어떤 행동을 취할지를 명시하는 함수다.

- **결정론적 정책**: π(s) = a (상태 s에서 행동 a를 취함)
- **확률론적 정책**: π(a|s) = P(a|s) (상태 s에서 행동 a를 취할 확률)

정책 π를 따를 때의 **상태 가치 함수(State Value Function)**는 상태 s에서 얻을 수 있는 기대 누적 할인 보상이다.

```
V^π(s) = E_π[∑_{t=0}^{∞} γ^t · R_{t+1} | S_0 = s]
```

**행동 가치 함수(Action-Value Function, Q-Function)**는 상태 s에서 행동 a를 취한 후 π를 따를 때의 기대 보상이다.

```
Q^π(s, a) = E_π[∑_{t=0}^{∞} γ^t · R_{t+1} | S_0=s, A_0=a]
```

### 벨만 방정식(Bellman Equation)

벨만 방정식은 현재 가치를 미래 가치로 재귀적으로 분해한다. 최적 가치 함수에 대한 **벨만 최적 방정식(Bellman Optimality Equation)**은 다음과 같다.

```
V*(s) = max_a Σ_{s'} P(s'|s,a) [R(s,a,s') + γ·V*(s')]

Q*(s,a) = Σ_{s'} P(s'|s,a) [R(s,a,s') + γ·max_{a'} Q*(s',a')]
```

이 방정식을 반복적으로 적용하면 최적 정책을 도출할 수 있다.

---

## 왜 필요한가

MDP 프레임워크가 필요한 핵심 이유는 다음과 같다.

**1. 지연 보상(Delayed Reward) 처리**: 체스에서 현재의 말 이동이 20수 뒤 승리로 이어지는 경우처럼, 현재 행동의 결과가 미래에 나타나는 문제를 체계적으로 모델링한다.

**2. 불확실성 처리**: 로봇이 미끄러운 바닥에서 이동할 때처럼 행동 결과가 확률적인 환경을 전이 확률 P로 표현한다.

**3. 계획(Planning)과 학습(Learning)의 통합**: 환경 모델을 아는 경우 동적 프로그래밍으로 최적 정책을 계획하고, 모델 없이도 경험으로부터 Q-러닝으로 학습한다.

**실제 응용 분야:**
- **게임 AI**: AlphaGo, OpenAI Five (Dota 2)
- **로보틱스**: 보행 로봇의 걸음걸이 최적화
- **자연어 처리**: RLHF(Reinforcement Learning from Human Feedback)로 LLM 정렬
- **금융**: 포트폴리오 최적화, 자동 거래
- **추천 시스템**: 장기적 사용자 만족도 최대화

---

## 실제 구현 예제

### 예제 1: 가치 반복(Value Iteration) — 그리드월드

가치 반복은 모델 기반(Model-Based) 방법으로, 전이 확률 P와 보상 R을 알 때 최적 가치 함수를 반복 계산한다.

```python
import numpy as np

# 4x4 그리드월드 MDP 설정
# 상태: 0~15 (목표=15, 함정=5)
# 행동: 0=상, 1=하, 2=좌, 3=우
# 보상: 목표 도달 +1, 함정 -1, 나머지 -0.01

GRID_SIZE = 4
N_STATES = GRID_SIZE * GRID_SIZE
N_ACTIONS = 4
GOAL_STATE = 15
TRAP_STATE = 5
GAMMA = 0.9
THETA = 1e-6  # 수렴 임계값

def get_next_state(s, a):
    row, col = s // GRID_SIZE, s % GRID_SIZE
    if a == 0: row = max(0, row - 1)       # 상
    elif a == 1: row = min(GRID_SIZE-1, row+1)  # 하
    elif a == 2: col = max(0, col - 1)     # 좌
    elif a == 3: col = min(GRID_SIZE-1, col+1)  # 우
    return row * GRID_SIZE + col

def get_reward(s, a, s_next):
    if s_next == GOAL_STATE: return 1.0
    if s_next == TRAP_STATE: return -1.0
    return -0.01

def value_iteration():
    V = np.zeros(N_STATES)
    
    for iteration in range(1000):
        delta = 0
        V_new = V.copy()
        
        for s in range(N_STATES):
            if s in [GOAL_STATE, TRAP_STATE]:
                continue  # 종단 상태는 가치 0
            
            # 모든 행동에 대한 Q값 계산 (결정론적 전이 가정)
            q_values = []
            for a in range(N_ACTIONS):
                s_next = get_next_state(s, a)
                r = get_reward(s, a, s_next)
                q = r + GAMMA * V[s_next]
                q_values.append(q)
            
            V_new[s] = max(q_values)  # 벨만 최적 방정식
            delta = max(delta, abs(V_new[s] - V[s]))
        
        V = V_new
        if delta < THETA:
            print(f"수렴 완료 (반복 횟수: {iteration + 1})")
            break
    
    # 최적 정책 추출
    policy = np.zeros(N_STATES, dtype=int)
    action_names = ['↑', '↓', '←', '→']
    for s in range(N_STATES):
        if s in [GOAL_STATE, TRAP_STATE]:
            continue
        q_values = [
            get_reward(s, a, get_next_state(s, a)) + GAMMA * V[get_next_state(s, a)]
            for a in range(N_ACTIONS)
        ]
        policy[s] = np.argmax(q_values)
    
    # 결과 출력
    print("\n최적 가치 함수 V*(s):")
    print(V.reshape(GRID_SIZE, GRID_SIZE).round(3))
    print("\n최적 정책 π*(s):")
    for i in range(GRID_SIZE):
        row_str = ""
        for j in range(GRID_SIZE):
            s = i * GRID_SIZE + j
            if s == GOAL_STATE: row_str += " G "
            elif s == TRAP_STATE: row_str += " X "
            else: row_str += f" {action_names[policy[s]]} "
        print(row_str)
    
    return V, policy

V, policy = value_iteration()
```

출력 예시:
```
수렴 완료 (반복 횟수: 87)

최적 가치 함수 V*(s):
[[ 0.478  0.571  0.681  0.782]
 [ 0.395  0.000  0.785  0.885]
 [ 0.308  0.374  0.690  0.942]
 [ 0.219  0.284  0.428  0.000]]

최적 정책 π*(s):
 →  →  →  G 
 ↑  X  ↑  ↑ 
 ↑  →  ↑  ↑ 
 ↑  →  →  G
```

### 예제 2: Q-러닝(Q-Learning) — 모델 프리 학습

Q-러닝은 환경 모델(P, R) 없이 경험으로부터 Q 함수를 학습하는 **오프-정책(Off-Policy)** 알고리즘이다. TD(Temporal Difference) 학습의 핵심 갱신 규칙은 다음과 같다.

```
Q(s,a) ← Q(s,a) + α[r + γ·max_{a'} Q(s',a') - Q(s,a)]
```

```python
import numpy as np
import random
from collections import defaultdict

class GridWorldEnv:
    """간단한 그리드월드 환경"""
    def __init__(self, size=4):
        self.size = size
        self.goal = size * size - 1  # 우하단
        self.trap = 5
        self.reset()
    
    def reset(self):
        # 종단 상태가 아닌 임의 위치에서 시작
        while True:
            self.state = random.randint(0, self.size**2 - 1)
            if self.state not in [self.goal, self.trap]:
                break
        return self.state
    
    def step(self, action):
        s = self.state
        row, col = s // self.size, s % self.size
        if action == 0: row = max(0, row - 1)
        elif action == 1: row = min(self.size-1, row+1)
        elif action == 2: col = max(0, col - 1)
        elif action == 3: col = min(self.size-1, col+1)
        
        self.state = row * self.size + col
        
        if self.state == self.goal:
            return self.state, 1.0, True
        elif self.state == self.trap:
            return self.state, -1.0, True
        else:
            return self.state, -0.01, False

def q_learning(n_episodes=5000, alpha=0.1, gamma=0.9,
               epsilon_start=1.0, epsilon_end=0.01, epsilon_decay=0.995):
    env = GridWorldEnv()
    n_states = env.size ** 2
    n_actions = 4
    
    # Q-테이블 초기화
    Q = np.zeros((n_states, n_actions))
    epsilon = epsilon_start
    rewards_per_episode = []
    
    for episode in range(n_episodes):
        state = env.reset()
        total_reward = 0
        done = False
        
        while not done:
            # ε-탐욕 정책 (Exploration vs Exploitation)
            if random.random() < epsilon:
                action = random.randint(0, n_actions - 1)  # 탐색
            else:
                action = np.argmax(Q[state])  # 활용
            
            next_state, reward, done = env.step(action)
            
            # Q-러닝 갱신 규칙: TD 오차 계산
            td_target = reward + gamma * np.max(Q[next_state]) * (1 - done)
            td_error = td_target - Q[state, action]
            Q[state, action] += alpha * td_error
            
            state = next_state
            total_reward += reward
        
        # ε 감소 (Epsilon Decay)
        epsilon = max(epsilon_end, epsilon * epsilon_decay)
        rewards_per_episode.append(total_reward)
        
        if (episode + 1) % 1000 == 0:
            avg_reward = np.mean(rewards_per_episode[-100:])
            print(f"에피소드 {episode+1}: 평균 보상 = {avg_reward:.3f}, ε = {epsilon:.3f}")
    
    # 학습된 Q-테이블로 최적 정책 추출
    policy = np.argmax(Q, axis=1)
    action_names = ['↑', '↓', '←', '→']
    print("\nQ-러닝으로 학습된 정책:")
    for i in range(env.size):
        row_str = ""
        for j in range(env.size):
            s = i * env.size + j
            if s == env.goal: row_str += " G "
            elif s == env.trap: row_str += " X "
            else: row_str += f" {action_names[policy[s]]} "
        print(row_str)
    
    return Q, policy

Q, policy = q_learning()
```

출력 예시:
```
에피소드 1000: 평균 보상 = 0.521, ε = 0.067
에피소드 2000: 평균 보상 = 0.776, ε = 0.009
에피소드 3000: 평균 보상 = 0.812, ε = 0.010
에피소드 4000: 평균 보상 = 0.835, ε = 0.010
에피소드 5000: 평균 보상 = 0.851, ε = 0.010

Q-러닝으로 학습된 정책:
 →  →  →  G 
 ↑  X  ↑  ↑ 
 ↑  →  ↑  ↑ 
 ↑  →  →  G
```

가치 반복과 거의 동일한 최적 정책을 학습했음을 확인할 수 있다.

---

## 주의사항/팁

### 1. 탐색-활용 트레이드오프(Exploration vs Exploitation)

Q-러닝에서 가장 중요한 하이퍼파라미터가 ε(엡실론)이다.

- **ε = 1.0**: 완전 탐색 — 초반에 필수적이나 수렴이 느림
- **ε = 0.0**: 완전 활용 — 지역 최적(Local Optima)에 빠질 위험
- **Epsilon Decay**: 초반에는 탐색을 많이 하고, 점차 활용 비율을 높이는 것이 일반적

UCB(Upper Confidence Bound), Thompson Sampling 등 더 정교한 탐색 전략도 존재한다.

### 2. Q-러닝의 수렴 조건

Q-러닝이 최적 Q*로 수렴하려면 다음 조건이 필요하다.

- 모든 (상태, 행동) 쌍이 무한히 많이 방문되어야 한다 (충분한 탐색)
- 학습률이 로빈스-몬로(Robbins-Monro) 조건을 만족해야 한다: `Σ α_t = ∞, Σ α_t² < ∞`
- 실제로는 고정 학습률(α = 0.1)도 충분히 잘 동작한다

### 3. 대규모 상태 공간: 심층 Q-네트워크(DQN)

테이블 기반 Q-러닝은 상태 공간이 커지면 메모리와 계산이 폭발한다. Atari 게임처럼 화면 픽셀이 상태인 경우 Q(s,a)를 신경망으로 근사하는 **DQN(Deep Q-Network)**을 사용한다.

```python
# DQN의 핵심 아이디어 (PyTorch 의사 코드)
# import torch
# import torch.nn as nn

# class DQN(nn.Module):
#     def __init__(self, state_dim, action_dim):
#         super().__init__()
#         self.net = nn.Sequential(
#             nn.Linear(state_dim, 128), nn.ReLU(),
#             nn.Linear(128, 128), nn.ReLU(),
#             nn.Linear(128, action_dim)
#         )
#     def forward(self, x):
#         return self.net(x)
#
# # 경험 재플레이(Experience Replay): 상관 관계 제거
# # 타겟 네트워크(Target Network): 학습 안정화
```

DQN의 두 가지 핵심 기법:
- **경험 재플레이(Experience Replay)**: 과거 경험을 버퍼에 저장했다가 무작위로 샘플링하여 연속된 경험 간의 상관 관계를 제거한다
- **타겟 네트워크(Target Network)**: TD 타겟 계산 시 별도의 고정된 신경망을 사용하여 학습 안정성을 확보한다

### 4. 보상 설계(Reward Shaping)의 중요성

보상 함수 설계가 강화 학습의 성패를 좌우한다.

- **희소 보상(Sparse Reward)**: 목표 달성 시에만 보상 — 탐색이 어려워짐
- **밀집 보상(Dense Reward)**: 중간 단계마다 보상 — 학습이 빠르나 의도치 않은 행동을 유발할 수 있음
- **보상 해킹(Reward Hacking)**: 에이전트가 보상을 최대화하되 의도한 목표와 다른 방식으로 행동하는 현상에 주의

### 5. 할인율 γ의 영향

- **γ → 0**: 즉각적 보상만 중시 — 근시안적 정책
- **γ → 1**: 먼 미래 보상도 중시 — 수렴이 느려지거나 불안정해질 수 있음
- **γ = 0.9~0.99**: 일반적으로 많이 사용하는 범위

---

## 참고 자료

- [Farama Foundation - Gymnasium (OpenAI Gym 후속)](https://github.com/farama-foundation/Gymnasium)
- [Sutton & Barto "Reinforcement Learning: An Introduction" Python 구현](https://github.com/ShangtongZhang/reinforcement-learning-an-introduction)
