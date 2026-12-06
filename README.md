

<!DOCTYPE html>
<html lang="pl">
<head>
  <meta charset="UTF-8">
  <title>Podzespoły komputera – Pappe Filip</title>
  <style>
    body {
      font-family: Calibri, Arial, sans-serif;
      background-color: #f4f4f4;
      display: flex;
      justify-content: center;
      padding: 20px;
    }
    table {
      border-collapse: collapse;
      width: 900px;
      background-color: #ffffff;
      box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
    }
    th, td {
      border: 1px solid #8c8c8c;
      padding: 8px 10px;
      text-align: center;
      vertical-align: top;
      font-size: 13px;
    }
    .title-row th {
      background-color: #d9d9d9;
      color: #404040;
      font-size: 18px;
      font-weight: bold;
      padding: 12px;
      vertical-align: middle;
    }
    .header-row th {
      background-color: #e6e6e6;
      color: #404040;
      font-weight: bold;
      font-size: 12px;
    }
    /* Wiersz 1 - ciemnoszary */
    .row-dark {
      background-color: #7f7f7f;
      color: #ffffff;
    }
    /* Wiersz 2 - jasnoszary/niebieskawy z kreskami */
    .row-mid {
      background-color: #a6b1be;
      color: #404040;
      height: 110px;
      vertical-align: middle;
    }
    /* Wiersz 3 - jasnoszary */
    .row-light {
      background-color: #bfbfbf;
      color: #404040;
    }
    /* Kolumna z cenami - pomarańczowa */
    .price-col {
      background-color: #c55a11;
      color: #ffffff;
      font-weight: normal;
      width: 95px;
    }
  </style>
</head>
<body>

  <table>
    <thead>
      <tr class="title-row">
        <th colspan="8">Podzespoły komputera – Pappe Filip</th>
      </tr>
      <tr class="header-row">
        <th>Procesor</th>
        <th>Karta<br>graficzna</th>
        <th>Płyta<br>główna</th>
        <th>Pamięć<br>RAM</th>
        <th>Dyski<br>twarde</th>
        <th>Zasilacz</th>
        <th>Chłodzenie</th>
        <th>Ceny kompletu</th>
      </tr>
    </thead>
    <tbody>
      <!-- Wiersz 1 -->
      <tr class="row-dark">
        <td>AMD<br>Ryzen 9<br>7950X3D</td>
        <td>NVIDIA<br>GeForce<br>RTX 4090<br>24 GB</td>
        <td>MSI MEG<br>X670E<br>ACE</td>
        <td>64 GB<br>DDR5<br>6000<br>MHz<br>(2x32<br>GB)</td>
        <td>Samsung<br>990 Pro<br>2 TB<br>(PCIe 4.0)</td>
        <td>be quiet! Dark<br>Power 13<br>1200W</td>
        <td>Corsair iCUE<br>H150i Elite<br>360mm AIO</td>
        <td class="price-col">18 000–19<br>000 zł</td>
      </tr>

      <!-- Wiersz 2 -->
      <tr class="row-mid">
        <td>—</td>
        <td>—</td>
        <td>—</td>
        <td>—</td>
        <td>—</td>
        <td>—</td>
        <td>—</td>
        <td class="price-col" style="vertical-align: top;">7 000–7<br>500 zł</td>
      </tr>

      <!-- Wiersz 3 -->
      <tr class="row-light">
        <td>AMD<br>Ryzen 5<br>5600</td>
        <td>NVIDIA<br>GeForce<br>GTX<br>1660<br>SUPER</td>
        <td>MSI<br>B550M<br>Pro</td>
        <td>16 GB<br>DDR4<br>3200<br>MHz<br>(2x8<br>GB)</td>
        <td>Crucial<br>P3 Plus 1<br>TB (PCIe<br>4.0)</td>
        <td>SilentiumPC<br>Vero L3<br>600W (80+<br>Bronze)</td>
        <td>standardowy<br>cooler BOX</td>
        <td class="price-col">2 200–2<br>400 zł</td>
      </tr>
    </tbody>
  </table>

</body>
</html>
