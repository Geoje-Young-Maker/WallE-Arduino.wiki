```mermaid
flowchart TD
    subgraph FFI["C/C++ 브릿지"]
        d1[delay] --> f1[extern delayms 호출 → Rust delayms]
        s1[setupcpp] --> f2[extern setupasm 호출 → assembly setup]
        l1[loopcpp] --> f3[extern loopasm 호출 → assembly loop]
    end
```
