```mermaid
flowchart TD
    subgraph Motor["Motor 구조체"]
        m1[Motor::new 생성]
        m1 --> m2[in1..in4 초기화: Low]
        m2 --> m3[pwm 활성화, duty 128]
        m3 --> m4[속도 초기값 128, 상태 Forward]
    end
```
```mermaid
flowchart TD
    subgraph Methods["Motor 메서드"]
        ms1[setspeed] --> ms2[pwm duty 설정, speed 저장]
        ms3[setstatus] --> ms4[motor_status 저장]
        mm1[movemoter] --> mm2{motor_status 확인}
        mm2 --> fwd[Forward → in1 High, in2 Low, in3 Low, in4 High]
        mm2 --> bwd[Backward → in1 Low, in2 High, in3 High, in4 Low]
        mm2 --> left[TurnLeft → in1 Low, in2 High, in3 Low, in4 High]
        mm2 --> right[TurnRight → in1 High, in2 Low, in3 High, in4 Low]
    end
```
