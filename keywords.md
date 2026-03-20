# 🔑 Java Keywords 

## 🧠 volatile (Java 1.5)

**Что делает:**
- Значение примитива может копироваться каждым потоком.
- Volitile запрещает кэширование переменной в thread-local

**Важно:**
- НЕ делает операции атомарными

**Пример:**
```java
volatile boolean running = true;

while (running) {
    // другой поток может остановить цикл
}
