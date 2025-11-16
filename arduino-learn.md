# Arduino Learn Notes
<br>

### api usage

```cpp
lcd.setCursor(0,1);  // 第一个参数是列，第二个参数是行
lcd.print("Hello World!");
```

```cpp
int contrastPin=6;
int constrastLevel=100;  // 0 - 255
analogWrite(contrastPin,constrastLevel);  // 使用pwm模拟电位器
```

```cpp
pinMode(rwPin,OUTPUT);  // NY
digitalWrite(rwPin,LOW);  // 把一个引脚设置为低电平
```

- `millis()` 读取自从启动过了多少ms。