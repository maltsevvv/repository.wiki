[Welcome to the rnspi group!](https://t.me/rnspi)  
<img width="157" height="157" alt="rnspi" src="https://github.com/user-attachments/assets/cd94a255-5c35-4f13-95ad-656e1e196acf" />  

# Components image
<img width="100" title="Raspberry PI" alt="RaspberryPI" src="https://github.com/user-attachments/assets/e3f91c35-38ef-4fc9-89a4-b00495a97a8c" />
<img width="100" title="HDMI-VGA adapter" alt="vga" src="https://github.com/user-attachments/assets/d8c6df75-925c-4f2e-a3eb-87aeac666f2c" />
<img width="100" title="Micro HDMI-HDMI for Raspberry PI4" alt="micro-hdmi" src="https://github.com/user-attachments/assets/505cdc39-3ad1-40bc-9a7c-8b68e24435c5" />
<img width="100" title="MCP2515 and TJA1050. Not recommended without modifications" alt="mcp2515TJA1050v" src="https://github.com/user-attachments/assets/aa25383d-f711-41bf-98fa-ab750d5ee3cd" />
<img width="110" title="MCP2515 and SN65HVD230. Recommended for Raspberry" alt="mcp2515sn650v" src="https://github.com/user-attachments/assets/df3620cc-c732-4533-8e93-f80877dae45d" />
<img width="90" title="External audio card. PCM5102a" alt="pcm5102av" src="https://github.com/user-attachments/assets/6c4f74e4-3d7a-467b-8930-59cabf4a5642" />
<img width="110" title="The DC-DC MP1584EN is a miniature step-down (buck) DC-DC converter." alt="mp1584" src="https://github.com/user-attachments/assets/2f308d8a-9e72-45f4-b564-f43051535c4f" />
<img width="100" title="Micro SD card 16GB" alt="sd" src="https://github.com/user-attachments/assets/f0c1ad5b-0e45-412a-9093-d7515051c7e0" />

---
1. Можно использовать:
    - Raspberry Pi Zero 2W ✅
    - Raspberry Pi 2 ✅
    - Raspberry Pi 3 ✅
    - Raspberry Pi 4 ✅
    - Raspberry Pi 5 ⁉️
2. HDMI-VGA адаптер, рекомендуется использовать, от производителя Vention (т.к они гораздо реже, оказываются некачественными.)  
3. Для Raspberry PI4, используем переходник micro hdmi (папа) - HDMI (мама)   
3. MCP2515 can-bus модуль.  
    - Рекомендуется использовать MCP2515 с чипом **SN65HVD230**, т.к он работает от 3.3v. и  GPIO на Raspberry работают от 3.3v. ✅  
    - Не рекомендуется использовать MCP2515 с чипом TJA1050, т.к он работает от 5v., а GPIO на Raspberry работают от 3.3v. ❌  
        - т.к именно canbus модули с чипом TJA1050, больше распрстранены, то и можно их модифицировать для работы с Raspberry:
            > Перепоять чип TJA1050 на SN65HVD230. Тогда плата, будет как оригинальная. Чипы по пасадочным местам одинаковые.
            > Разделить питание на плате. Отпаять ножку питания чипа MCP2515, от платы и подключить её, к 3.3v Raspberry. ❗такая схема не работает с Raspberrypi 4. Она не загружается.

4. Внешняя аудио карта PCM5102a DAC. Значительно улучшает звук.  
4. DC-DC понижающий преобразователь **12v to 5v** на базе MP1584. Уменьшает шумы (помехи, фон, наводки) при работе Raspberry.  
5. Micro SD карта, от 16GB для записи образа и хранения данных.