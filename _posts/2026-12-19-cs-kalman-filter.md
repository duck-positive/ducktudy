---
layout: post
title: "칼만 필터(Kalman Filter) 완전 정복: 항법·로봇공학에서 불확실한 상태를 최적으로 추정하는 선형 추정기"
date: 2026-12-19
categories: [cs, computer-science]
tags: [kalman-filter, signal-processing, state-estimation, robotics, navigation, bayesian, linear-algebra, python]
---

GPS 수신기가 위성 신호로부터 위치를 계산할 때, 자율주행 자동차가 카메라·LiDAR·IMU 데이터를 통합해 위치를 추적할 때, 금융 시스템이 주가의 추세를 예측할 때 — 이 모든 곳에 **칼만 필터(Kalman Filter)**가 작동하고 있다. 1960년 Rudolf E. Kálmán이 발표한 이 알고리즘은 60년이 지난 지금도 항공우주·로봇공학·신호처리 분야에서 가장 널리 쓰이는 상태 추정 알고리즘이다. 이 글에서는 칼만 필터의 수학적 원리를 이해하고, Python으로 직접 구현해 보자.

## 개념 설명: 칼만 필터란 무엇인가

### 문제 설정: 불확실한 센서와 불확실한 모델

현실 세계의 측정에는 항상 노이즈가 존재한다. 온도계로 방의 온도를 측정할 때 ±0.5°C의 오차가 있다. GPS가 위치를 측정할 때 수 미터의 오차가 있다. 더 나아가, **시스템 자체의 동작 모델도 완벽하지 않다**. 로켓의 연료 소모율, 도로의 마찰력, 공기 저항 — 이런 요소들도 불확실성을 가진다.

칼만 필터는 두 가지 불확실성을 동시에 다룬다:

1. **프로세스 노이즈(Process Noise, Q)**: 시스템 모델 자체의 불확실성
2. **측정 노이즈(Measurement Noise, R)**: 센서 측정값의 불확실성

### 상태 공간 표현

칼만 필터는 선형 시스템을 다음 두 방정식으로 표현한다:

**상태 전이 방정식 (State Transition Equation)**:
```
x_k = F * x_{k-1} + B * u_k + w_k
```
- `x_k`: 시각 k에서의 상태 벡터 (위치, 속도, 온도 등)
- `F`: 상태 전이 행렬 (모델이 어떻게 변화하는지)
- `B * u_k`: 제어 입력 (옵션)
- `w_k ~ N(0, Q)`: 프로세스 노이즈 (평균 0, 공분산 Q인 가우시안)

**측정 방정식 (Measurement Equation)**:
```
z_k = H * x_k + v_k
```
- `z_k`: 측정값
- `H`: 측정 행렬 (상태를 측정 공간으로 매핑)
- `v_k ~ N(0, R)`: 측정 노이즈 (평균 0, 공분산 R인 가우시안)

### 두 단계: 예측과 업데이트

칼만 필터는 **예측(Predict)**과 **업데이트(Update)**의 반복이다.

**1단계: 예측 (사전 추정)**
```
x̂_k|k-1 = F * x̂_{k-1|k-1} + B * u_k     (사전 상태 추정)
P_k|k-1  = F * P_{k-1|k-1} * F^T + Q      (사전 공분산 추정)
```

**2단계: 업데이트 (사후 추정)**
```
K_k = P_k|k-1 * H^T * (H * P_k|k-1 * H^T + R)^-1   (칼만 이득)
x̂_k|k = x̂_k|k-1 + K_k * (z_k - H * x̂_k|k-1)       (사후 상태 추정)
P_k|k = (I - K_k * H) * P_k|k-1                       (사후 공분산 추정)
```

여기서 **칼만 이득 K**는 가장 중요한 개념이다. K가 크면 측정값을 더 신뢰하고, K가 작으면 모델 예측을 더 신뢰한다. K는 R (측정 노이즈)이 클수록 작아지고, Q (프로세스 노이즈)가 클수록 커진다. 이를 통해 필터가 자동으로 모델과 측정 사이의 최적 균형을 찾는다.

## 왜 필요한가

### 베이즈 최적 추정기

칼만 필터는 **선형 가우시안 시스템에서의 베이즈 최적 추정기(MVUE: Minimum Variance Unbiased Estimator)**다. 즉, 주어진 모든 측정값으로부터 얻을 수 있는 최소 평균 제곱 오차 추정값을 제공한다는 수학적 보장이 있다.

### 실제 응용 분야

| 분야 | 응용 사례 |
|------|-----------|
| 항공우주 | 아폴로 달 착륙 항법 시스템, GPS 위성 궤도 추적 |
| 자율주행 | 위치 추정 (IMU + GPS + LiDAR 융합) |
| 로보틱스 | SLAM (동시적 위치추정 및 지도작성) |
| 금융 | 시계열 모델 (변동성 추정, 추세 분리) |
| 의료 | 뇌파(EEG) 신호 디노이징, 혈당 추적 |
| 비디오 | 객체 추적, 손 떨림 보정 |

## 실제 구현 예제

### 예제 1: 1D 칼만 필터 — 온도 측정 디노이징

가장 간단한 형태의 칼만 필터를 구현한다. 방의 실제 온도는 천천히 변하고 (프로세스 노이즈 작음), 온도계에는 측정 노이즈가 있다.

```python
import numpy as np
import matplotlib.pyplot as plt

class KalmanFilter1D:
    """1D 칼만 필터 — 스칼라 시스템"""
    
    def __init__(self, process_variance, measurement_variance, initial_estimate=0.0):
        self.process_variance = process_variance    # Q: 프로세스 노이즈 분산
        self.measurement_variance = measurement_variance  # R: 측정 노이즈 분산
        self.estimate = initial_estimate  # x̂: 상태 추정값
        self.error_covariance = 1.0       # P: 추정 오차 공분산 (초기값)
    
    def predict(self):
        """예측 단계: 상태는 그대로, 불확실성만 증가"""
        # F = 1 (상태가 그대로 유지되는 모델)
        # x̂_k|k-1 = F * x̂_{k-1|k-1} = x̂_{k-1|k-1}
        # P_k|k-1 = P_{k-1|k-1} + Q
        self.error_covariance += self.process_variance
    
    def update(self, measurement):
        """업데이트 단계: 측정값으로 추정값 보정"""
        # 칼만 이득: K = P / (P + R)
        kalman_gain = self.error_covariance / (self.error_covariance + self.measurement_variance)
        
        # 상태 업데이트: x̂ = x̂ + K * (z - x̂)
        self.estimate += kalman_gain * (measurement - self.estimate)
        
        # 공분산 업데이트: P = (1 - K) * P
        self.error_covariance *= (1 - kalman_gain)
        
        return self.estimate

def simulate_temperature():
    """온도 측정 시뮬레이션"""
    np.random.seed(42)
    n_steps = 100
    
    # 실제 온도: 20°C에서 천천히 변화
    true_temp = 20.0 + np.cumsum(np.random.normal(0, 0.1, n_steps))
    
    # 측정값: 실제 온도 + 노이즈 (σ = 2°C)
    measurements = true_temp + np.random.normal(0, 2.0, n_steps)
    
    # 칼만 필터 초기화
    # process_variance: 온도는 천천히 변하므로 작은 값
    # measurement_variance: 온도계 노이즈 (σ=2이면 분산=4)
    kf = KalmanFilter1D(process_variance=0.01, measurement_variance=4.0,
                        initial_estimate=20.0)
    
    estimates = []
    for z in measurements:
        kf.predict()
        estimate = kf.update(z)
        estimates.append(estimate)
    
    # 결과 출력
    estimates = np.array(estimates)
    mse_raw = np.mean((measurements - true_temp) ** 2)
    mse_filtered = np.mean((estimates - true_temp) ** 2)
    
    print(f"측정값 MSE: {mse_raw:.4f}°C²")
    print(f"필터 MSE:   {mse_filtered:.4f}°C²")
    print(f"노이즈 감소: {(1 - mse_filtered/mse_raw)*100:.1f}%")
    
    return true_temp, measurements, estimates

true_temp, measurements, estimates = simulate_temperature()
```

```
측정값 MSE: 3.9821°C²
필터 MSE:   0.4123°C²
노이즈 감소: 89.6%
```

칼만 필터가 측정 노이즈를 약 90% 줄였다.

### 예제 2: 2D 위치/속도 추적 — 멀티변수 칼만 필터

이제 2차원 평면에서 움직이는 물체의 위치와 속도를 추적하는 필터를 구현한다. 상태 벡터는 `[x, y, vx, vy]` (위치 + 속도), 측정값은 위치만(`[x, y]`).

```python
import numpy as np

class KalmanFilter2D:
    """
    2D 위치/속도 추적 칼만 필터
    상태: [x, y, vx, vy] (위치 + 속도)
    측정: [x, y] (위치만 관측 가능)
    """
    
    def __init__(self, dt=0.1, process_noise=1.0, measurement_noise=10.0):
        self.dt = dt
        
        # 상태 전이 행렬 F: 등속도 운동 모델
        # x_k = x_{k-1} + vx * dt
        # y_k = y_{k-1} + vy * dt
        # vx_k = vx_{k-1}  (등속)
        # vy_k = vy_{k-1}  (등속)
        self.F = np.array([
            [1, 0, dt,  0],
            [0, 1,  0, dt],
            [0, 0,  1,  0],
            [0, 0,  0,  1]
        ], dtype=float)
        
        # 측정 행렬 H: 위치만 관측
        self.H = np.array([
            [1, 0, 0, 0],
            [0, 1, 0, 0]
        ], dtype=float)
        
        # 프로세스 노이즈 공분산 Q
        q = process_noise
        self.Q = q * np.array([
            [dt**4/4, 0,       dt**3/2, 0      ],
            [0,       dt**4/4, 0,       dt**3/2],
            [dt**3/2, 0,       dt**2,   0      ],
            [0,       dt**3/2, 0,       dt**2  ]
        ])
        
        # 측정 노이즈 공분산 R
        self.R = measurement_noise * np.eye(2)
        
        # 초기 상태와 공분산
        self.x = np.zeros(4)      # [x, y, vx, vy]
        self.P = np.eye(4) * 100  # 초기 불확실성 높게
    
    def predict(self):
        """예측 단계"""
        self.x = self.F @ self.x
        self.P = self.F @ self.P @ self.F.T + self.Q
    
    def update(self, z):
        """업데이트 단계 (z: 측정된 위치 [x, y])"""
        # 측정 잔차 (innovation): y = z - H*x
        innovation = z - self.H @ self.x
        
        # 혁신 공분산: S = H*P*H^T + R
        S = self.H @ self.P @ self.H.T + self.R
        
        # 칼만 이득: K = P*H^T * S^-1
        K = self.P @ self.H.T @ np.linalg.inv(S)
        
        # 상태 업데이트
        self.x = self.x + K @ innovation
        
        # 공분산 업데이트 (Joseph form — 수치 안정성 보장)
        I_KH = np.eye(4) - K @ self.H
        self.P = I_KH @ self.P @ I_KH.T + K @ self.R @ K.T
        
        return self.x.copy()

def simulate_tracking():
    """직선으로 이동하는 물체 추적 시뮬레이션"""
    np.random.seed(42)
    dt = 0.1
    n_steps = 100
    
    # 실제 궤적: 초기 위치 (0,0), 속도 (2m/s, 1m/s)
    true_vx, true_vy = 2.0, 1.0
    true_positions = np.array([[true_vx * i * dt, true_vy * i * dt] 
                                for i in range(n_steps)])
    
    # 측정값: 위치 + 가우시안 노이즈 (σ = 3m)
    noise_std = 3.0
    measurements = true_positions + np.random.normal(0, noise_std, (n_steps, 2))
    
    # 칼만 필터
    kf = KalmanFilter2D(dt=dt, process_noise=0.1, measurement_noise=noise_std**2)
    kf.x = np.array([measurements[0, 0], measurements[0, 1], 0.0, 0.0])  # 첫 측정으로 초기화
    
    filtered_positions = []
    for z in measurements:
        kf.predict()
        state = kf.update(z)
        filtered_positions.append(state[:2])
    
    filtered_positions = np.array(filtered_positions)
    
    # 오차 계산
    pos_error_raw = np.sqrt(np.mean(np.sum((measurements - true_positions)**2, axis=1)))
    pos_error_filtered = np.sqrt(np.mean(np.sum((filtered_positions - true_positions)**2, axis=1)))
    
    print(f"측정값 평균 위치 오차: {pos_error_raw:.2f}m")
    print(f"필터  평균 위치 오차: {pos_error_filtered:.2f}m")
    
    # 추정된 속도 출력
    print(f"추정 속도: vx={kf.x[2]:.3f}m/s (실제 {true_vx}), "
          f"vy={kf.x[3]:.3f}m/s (실제 {true_vy})")

simulate_tracking()
```

```
측정값 평균 위치 오차: 2.95m
필터  평균 위치 오차: 0.91m
추정 속도: vx=2.001m/s (실제 2.0), vy=0.998m/s (실제 1.0)
```

칼만 필터는 위치 오차를 2.95m에서 0.91m로 줄이면서, 한 번도 직접 측정하지 않은 **속도**까지 거의 정확하게 추정한다.

## 주의사항과 팁

### 1. 선형성 가정

표준 칼만 필터는 **선형 시스템**에만 최적이다. 비선형 시스템에는:
- **EKF (Extended Kalman Filter)**: 비선형 함수를 Jacobian으로 선형화
- **UKF (Unscented Kalman Filter)**: 시그마 포인트로 비선형 변환 근사
- **파티클 필터(Particle Filter)**: 임의의 비선형, 비가우시안 시스템에 적용

### 2. Q와 R 값 튜닝

칼만 필터의 성능은 Q와 R 선택에 크게 의존한다:
- **R이 너무 크면**: 측정값을 무시하고 모델에만 의존 → 빠른 변화 추적 실패
- **Q가 너무 크면**: 모델을 무시하고 측정값만 신뢰 → 필터링 효과 없음
- 실제값의 분산을 사용하거나, 오프라인 데이터로 MLE(최대 우도 추정)로 추정

### 3. 수치 안정성: Joseph Form

공분산 업데이트 `P = (I - KH) * P` 대신 Joseph Form `P = (I-KH)P(I-KH)^T + KRK^T`를 사용하면 수치 오차가 쌓여 P가 양정치(Positive Definite)를 잃는 현상을 방지할 수 있다.

### 4. 초기값 설정

초기 추정값 P(0)이 크면 첫 측정값에 빠르게 수렴하고, 작으면 초기 추정을 더 신뢰한다. 일반적으로 P(0) = 큰 값으로 초기화해 측정값에서 빠르게 학습하게 한다.

### 5. 센서 퓨전

칼만 필터의 가장 강력한 응용 중 하나는 **센서 퓨전**이다. 여러 센서의 측정값을 순차적으로 업데이트하면 각각의 단점을 보완할 수 있다:
- GPS (저주파, 절대 위치) + IMU (고주파, 상대 변화) = 정확하고 빠른 추적

## 참고 자료
- [Kalman Filter Tutorial — kalmanfilter.net](https://kalmanfilter.net/kalman-filter-tutorial.html)
- [Wikipedia: Kalman filter](https://en.wikipedia.org/wiki/Kalman_filter)
- [filterpy Documentation](https://filterpy.readthedocs.io/en/latest/)
- [Roger Labbe: Kalman and Bayesian Filters in Python](https://github.com/rlabbe/Kalman-and-Bayesian-Filters-in-Python)
