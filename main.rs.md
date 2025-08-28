```mermaid
flowchart TD
    start[Start main] --> periph[Peripherals::take]
    periph --> pins["핀 초기화 : pins! 매크로"]
    pins --> timer["Timer2Pwm 생성"]
    timer --> i2c["I2C 초기화 : SDA, SCL, 100kHz"]
    i2c --> setup["unsafe { setupcpp() }"]
    setup --> motor["Motor 생성 (핀 + PWM)"]
    motor --> mstatus["Motor 상태 = Backward"]
    mstatus --> mspeed["Motor 속도 = 255"]
    mspeed --> mmove["Motor 동작 : movemoter()"]
    mmove --> lcd["LCD 초기화 : util::lcd::setup"]
    lcd --> loopstart["Loop 시작"]
    loopstart --> lcpp["unsafe { loopcpp() }"]
    lcpp --> llcd["LCD 루프 : util::lcd::_loop()"]
    llcd --> loopstart
```