<table>
<thead>
<tr>
  <td><strong>Address</strong></td>
  <td><strong>Name</strong></td>
  <td><strong>R/W</strong></td>
  <td><strong>Bit 7</strong></td>
  <td><strong>Bit 6</strong></td>
  <td><strong>Bit 5</strong></td>
  <td><strong>Bit 4</strong></td>
  <td><strong>Bit 3</strong></td>
  <td><strong>Bit 2</strong></td>
  <td><strong>Bit 1</strong></td>
  <td><strong>Bit 0</strong></td>
</tr>
<tr>
  <td colspan="11"><em>Battery Status Registers</em></td>
</tr>
<tr>
  <td>0x00</td>
  <td>CELL0</td>
  <td>R</td>
  <td colspan="8">CELL0(7:0)</td>
</tr>
<tr>
  <td>0x01</td>
  <td>CELL1</td>
  <td>R</td>
  <td colspan="8">CELL1(7:0)</td>
</tr>
<tr>
  <td>0x02</td>
  <td>CELL2</td>
  <td>R</td>
  <td colspan="8">CELL2(7:0)</td>
</tr>
<tr>
  <td colspan="11"><em>Movement Registers</em></td>
</tr>
<tr>
  <td>0x03</td>
  <td rowspan="2">XDIR</td>
  <td rowspan="2">R/W</td>
  <td colspan="8">XDIR(15:8)</td>
</tr>
<tr>
  <td>0x04</td>
  <td colspan="8">YDIR(7:0)</td>
</tr>
<tr>
  <td>0x05</td>
  <td rowspan="2">YDIR</td>
  <td rowspan="2">R/W</td>
  <td colspan="8">YDIR(15:8)</td>
</tr>
<tr>
  <td>0x06</td>
  <td colspan="8">YDIR(7:0)</td>
</tr>
<tr>
  <td>0x07</td>
  <td rowspan="2">WDIR</td>
  <td rowspan="2">R/W</td>
  <td colspan="8">WDIR(15:8)</td>
</tr>
<tr>
  <td>0x08</td>
  <td colspan="8">WDIR(7:0)</td>
</tr>
<tr>
  <td>0x09</td>
  <td>MOVETIME</td>
  <td>R/W</td>
  <td colspan="8">MOVETIME(7:0)</td>
</tr>
<tr>
  <td colspan="11"><em>Sound Registers</em></td>
</tr>
<tr>
  <td>0x??</td>
  <td>SOUND</td>
  <td>R/W</td>
  <td colspan="4">ON0TIME(7:4)</td>
  <td colspan="4">ON1TIME(3:0)</td>
</tr>
<tr>
  <td>0x??</td>
  <td>FREQ0</td>
  <td>R/W</td>
  <td colspan="8">FREQ0(7:0)</td>
</tr>
<tr>
  <td>0x??</td>
  <td>DUTY0</td>
  <td>R/W</td>
  <td colspan="8">DUTY0(7:0)</td>
</tr>
<tr>
  <td>0x??</td>
  <td>FREQ1</td>
  <td>R/W</td>
  <td colspan="8">FREQ1(7:0)</td>
</tr>
<tr>
  <td>0x??</td>
  <td>DUTY1</td>
  <td>R/W</td>
  <td colspan="8">DUTY1(7:0)</td>
</tr>
<tr>
  <td colspan="11"><em>Lighting Registers</em></td>
</tr>
<tr>
  <td>0x??</td>
  <td>LIGHTS0</td>
  <td>R/W</td>
  <td>SIDE</td>
  <td>DIPPED</td>
  <td>FULLBEAM</td>
  <td>REAR</td>
  <td>BRAKE</td>
  <td>LEFTIND</td>
  <td>RIGHTIND</td>
  <td>REVERSE</td>
</tr>
<tr>
  <td>0x??</td>
  <td>LIGHTS1</td>
  <td>R/W</td>
  <td></td>
  <td></td>
  <td></td>
  <td></td>
  <td></td>
  <td>FOGFRONT</td>
  <td>FOGREAR</td>
  <td>HAZARD</td>
</tr>
<tr>
  <td></td>
  <td></td>
  <td></td>
  <td></td>
  <td></td>
  <td></td>
  <td></td>
  <td></td>
  <td></td>
  <td></td>
  <td></td>
</tr>
<tr>
  <td></td>
  <td></td>
  <td></td>
  <td></td>
  <td></td>
  <td></td>
  <td></td>
  <td></td>
  <td></td>
  <td></td>
  <td></td>
</tr>
</thead>