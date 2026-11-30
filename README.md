# fhss-simulation
Ця блок-схема в GNURadio наочно демонструє принцип роботи ППРЧ (псевдовипадкова перебудова робочої частоти, англ. FHSS) та її ефективність для передачі даних в умовах ворожої РЕБ. Для спрощення ми побудували проєкт на базі передавача та приймача з модуляцією BPSK (які обмінюються випадковими 8-бітними числами), додавши механізм псевдовипадкової зміни несучої частоти передавачем, до якої підлаштовується приймач. У реальних системах, що використовують FHSS, зміна частоти відбувається значно швидше і в ширшому діапазоні, а синхронізація між передавачем і приймачем реалізована надійніше. Проте цей проєкт, попри певні спрощення, все одно демонструє, як працює FHSS і навіщо вона застосовується; саме цього ми й прагнули досягти. Нижче наведено скріншоти та демонстрацію.
Створено в вересні-жовтні 2026 для хакатону.

ENG:
This GNURadio flowgraph visually demonstrates how FHSS (Frequency-Hopping Spread Spectrum) works, and how it can help deliver data while there is active enemy jamming. For simplicity's sake, we based the project on a BPSK transmitter and receiver (sending and receiving random 8-bit numbers), and then we made the transmitter pseudorandomly change the carrier frequency, while the receiver adapted to it. Real systems that rely on FHSS "hop" way faster in a wider bandwidth, and TX/RX are synchronized in more robust ways, however, this project, albeit with some simplifications, still shows how FHSS works and why it is used, which is exactly what we were aiming for. Screenshots and a demo below. Created in september-october 2026 for a hackathon.


<img width="1830" height="1012" alt="image" src="https://github.com/user-attachments/assets/a2623fd4-0ca4-420c-81e1-c4b8aa14716f" />
<img width="1832" height="1026" alt="image" src="https://github.com/user-attachments/assets/fc7b76fa-b931-4f38-9394-f9c8d3b75437" />
<img width="567" height="633" alt="image" src="https://github.com/user-attachments/assets/28efc5b0-3a2c-4a35-85ce-cea54eb174e2" />

https://github.com/user-attachments/assets/46487c18-780e-400f-a75c-821293f621b8
