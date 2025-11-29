# Components image [Welcome to the rnspi group!](https://t.me/rnspi)  

<img width="157" height="157" alt="rnspi" src="https://github.com/user-attachments/assets/cd94a255-5c35-4f13-95ad-656e1e196acf" /> 
<img width="100" title="Raspberry PI" alt="RaspberryPI" src="https://github.com/user-attachments/assets/e3f91c35-38ef-4fc9-89a4-b00495a97a8c" />
<img width="100" title="HDMI-VGA adapter" alt="vga" src="https://github.com/user-attachments/assets/d8c6df75-925c-4f2e-a3eb-87aeac666f2c" />
<img width="100" title="MCP2515 and TJA1050. Not recommended without modifications" alt="mcp2515TJA1050v" src="https://github.com/user-attachments/assets/aa25383d-f711-41bf-98fa-ab750d5ee3cd" />
<img width="110" title="MCP2515 and SN65HVD230. Recommended for Raspberry" alt="mcp2515sn650v" src="https://github.com/user-attachments/assets/df3620cc-c732-4533-8e93-f80877dae45d" />
<img width="90" title="External audio card. PCM5102a" alt="pcm5102av" src="https://github.com/user-attachments/assets/6c4f74e4-3d7a-467b-8930-59cabf4a5642" />
<img width="110" title="The DC-DC MP1584EN is a miniature step-down (buck) DC-DC converter." alt="mp1584" src="https://github.com/user-attachments/assets/2f308d8a-9e72-45f4-b564-f43051535c4f" />
<img width="100" title="Micro SD card 16GB" alt="sd" src="https://github.com/user-attachments/assets/f0c1ad5b-0e45-412a-9093-d7515051c7e0" />
<img width="100" title="Micro HDMI-HDMI for Raspberry PI4" alt="micro-hdmi" src="https://github.com/user-attachments/assets/505cdc39-3ad1-40bc-9a7c-8b68e24435c5" />
<img width="100" title="Mini HDMI-HDMI for Raspberry PI Zero 2W" alt="mini-hdmi" src="https://github.com/user-attachments/assets/156465d7-9920-4370-ba12-6c121d12ba83" />
<img width="100" title="VGA connector without soldering" alt="vga" src="https://github.com/user-attachments/assets/9d94c79c-a48a-42ca-83d3-5e84d7268994" />
<img width="100" title="Resistor 1k ohm 1/4 watt 2piece" alt="Resistor 1k ohm 1/4 watt" src="https://github.com/user-attachments/assets/c27216ea-bb59-4f05-b677-0ad97594ee21" />


---

1. You can use any Raspberry Pi versions except 1, Zero, Zero w:
    - Raspberry Pi Zero 2W ✅
    - Raspberry Pi 2 ✅
    - Raspberry Pi 3 ✅
    - Raspberry Pi 4 ✅
    - Raspberry Pi 5 ⁉️
2. Recommend using an HDMI-VGA adapter from Vention (as they are much less likely to be defective). No-Name Chinese adapters, available for $2, may not display 480i.  
3. MCP2515 can-bus модуль.  
   <img width="100" alt="sn65hvd230" src="https://github.com/user-attachments/assets/72264a30-6cb5-45fc-9a89-96adbab5823f" /> 
   <p style="margin-left: 20px;">✅ It is recommended to use the MCP2515 with the SN65HVD230 chip,<br> as it operates at 3.3v. The GPIO on the Raspberry Pi operates at 3.3v.</p>

   <img width="100" alt="tja1050" src="https://github.com/user-attachments/assets/77a92179-8348-41fc-80c7-b84c3653c088" />
   <p style="margin-left: 20px;">❌ It is not recommended to use the MCP2515 with the TJA1050 chip,<br>since it operates from 5v, and the GPIO on the Raspberry Pi operates from 3.3v.</p>

    - Since Canbus modules with the TJA1050 chip are more common, they can be modified to work with the Raspberry Pi:
      > 1. Resolder the TJA1050 chip to the SN65HVD230. The chips have the same footprint.  
      > <img width="300" alt="replace tja1050" src="https://github.com/user-attachments/assets/1ef20efd-f145-4672-95d1-3d83bfa078fc" />

      > 2. Using the TJA1050, you can split the power supply on the Canbus board. Unsolder the MCP2515 chip's power pin (pin 18 (VCC)) from the board and connect it to the Raspberry Pi's 3.3V power supply.
      > <img width="300" alt="replace_tja1050" src="https://github.com/user-attachments/assets/984a3ad9-dd08-4486-8b88-9ff6f7e490d5" />

         ‼️This circuit will not work with the Raspberry Pi 4, which will not boot.  

4. External audio card PCM5102a DAC. Significantly improves sound.  
   <img width="200" alt="pcm5102_resould" src="https://github.com/user-attachments/assets/6d3014fa-f018-4e4c-a42e-7c87b09adf8b" />
5. A step-down 12V to 5V DC-DC converter based on the MP1584. Reduces noise (interference, hum, and interference) when operating the Raspberry Pi.  
6. Micro SD card with 16GB or more capacity (Class 10 or higher) for burning OS image and storing data..
7. For Raspberry PI 4, we use a micro HDMI (male) to HDMI (female) adapter.  
8. For Raspberry PI Zero 2W, we use a mini HDMI (male) to HDMI (female) adapter.
9. For those who don't like soldering, you can use a VGA connector without soldering.
10. Resistor 1k ohm 1/4 watt 2piece.
11. Connection board in Kicad [Downloads](https://github.com/maltsevvv/repository/raw/refs/heads/master/image/KiCad_rnspi_v04.zip)
	<details>
	  <summary>rnspi_List</summary>
	  <p><img width="100" title="rnspi_v04_top1" alt="rnspi_v04_top1" src="https://github.com/user-attachments/assets/fd75aa3a-f09d-4ef0-b420-b85941eac839" /> <img width="100" title="nspi_v04_bottom" alt="rnspi_v04_bottom" src="https://github.com/user-attachments/assets/281cde22-4ec7-4951-afc4-eb9cabaa505c" /> <img width="130" title="rnspi_v04_front" alt="rnspi_v04_front" src="https://github.com/user-attachments/assets/eb91b382-2021-4899-9fdb-28b04b2097bf" /></p>
	  <ul>
		<li>PinSocket_2x20_P2.54mm_Vertical 1piece</li>
		<li>PinSocket_1x09_P2.54mm_Vertical 1piece</li>
		<li>PinSocket_1x08_P2.54mm_Vertical 1piece</li>
		<li>PinSocket_1x06_P2.54mm_Vertical 1piece</li>
		<li>PinHeader_1x03_P2.54mm_Vertical 1piece</li>
		<li>PinSocket_1x02_P2.54mm_Vertical 5piece</li>
		<li>JST_XH_B3B-XH-A_1x03_P2.50mm_Vertical 1piece</li>
		<li>JST_XH_B2B-XH-A_1x02_P2.50mm_Vertical 3piece</li>
		<li>JST_EH_S3B-EH_1x03_P2.50mm_Horizontal 1piece</li>
		<li>JST_EH_S2B-EH_1x02_P2.50mm_Horizontal 1piece</li>
		<li>BarrelJack_Horizontal (dc005) 1piece</li>
	  </ul>
	</details>
