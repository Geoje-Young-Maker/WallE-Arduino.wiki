```mermaid
flowchart TD
    subgraph setup["setup(i2c)"]
        s1[Delay 생성] --> s2[LCD 인스턴스 생성]
        s2 --> s3[사용자 정의 문자 생성 create_char]
        s3 --> s4[LCD 초기화 init]
        s4 --> s5[LCD 백라이트 켜기]
        s5 --> s6[LCD에 WALL- 출력]
        s6 --> s7[static mut LCD 저장]
    end
```

***

```mermaid
flowchart TD
    subgraph loop["_loop()"]
        l1[unsafe LCD 접근] --> l2[delay_ms 2000]
        l2 --> l3[LCD 커서 0,0 위치]
        l3 --> l4[WALL- 다시 출력]
        l4 --> l5[사용자 정의 문자 출력]
    end
```
