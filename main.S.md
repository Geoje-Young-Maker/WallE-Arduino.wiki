```mermaid
flowchart TD
    subgraph ASM["Assembly"]
        s1[setupasm 시작] --> s2[DDRD7 출력으로 설정 sbi DDRD, 7]
        s2 --> s3[PORTD7 Low cbi PORTD,7]
        s3 --> s4[setupasm 종료 ret]
        l1[loopasm 시작] --> l2[loopasm 종료 ret]
    end
```
