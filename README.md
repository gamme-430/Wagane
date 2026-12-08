# Wagane
Bollo
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>AIS Certificate</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      background-color: #ffffff;
      color: #222222;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      display: flex;
      justify-content: center;
      min-height: 100vh;
    }

    .certificate-container {
      width: 100%;
      max-width: 780px;
      padding: 40px 45px;
      background-color: #ffffff;
    }

    .header {
      text-align: center;
      margin-bottom: 22px;
    }

    .header h1 {
      font-size: 16px;
      font-weight: 700;
      letter-spacing: 0.3px;
      color: #1a1a1a;
      margin-bottom: 4px;
    }

    .header p {
      font-size: 9.5px;
      font-weight: 700;
      letter-spacing: 0.2px;
      color: #222222;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      border: 1px solid #e2e4e7;
      margin-bottom: 10px;
    }

    th, td {
      text-align: left;
      padding: 7px 10px;
      font-size: 10px;
      border-bottom: 1px solid #e2e4e7;
    }

    th {
      background-color: #f3f4f6;
      font-weight: 700;
      color: #1a1a1a;
      width: 42%;
    }

    th:last-child {
      width: 58%;
    }

    td {
      color: #333333;
      font-weight: 400;
    }

    tr:last-child td {
      border-bottom: none;
    }

    .generated-date {
      font-size: 9.5px;
      color: #333333;
      margin-top: 8px;
    }

    @media print {
      body {
        margin: 0;
        padding: 0;
      }
      .certificate-container {
        max-width: 100%;
        padding: 30px;
      }
    }
  </style>
</head>
<body>
  <div class="certificate-container">
    <div class="header">
      <h1>AIS CERTIFICATE</h1>
      <p>ANNUAL INSPECTION CERTIFICATE</p>
    </div>

    <table>
      <thead>
        <tr>
          <th>Field</th>
          <th>Value</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>Serial Number</td>
          <td>AIS-13-13-011000001900</td>
        </tr>
        <tr>
          <td>Plate Number</td>
          <td>OR-01-61577</td>
        </tr>
        <tr>
          <td>Chassis Number</td>
          <td>MD2A25BZ1JWD70036</td>
        </tr>
        <tr>
          <td>Bolo Plate</td>
          <td>OR</td>
        </tr>
        <tr>
          <td>Bolo Year</td>
          <td>2019</td>
        </tr>
        <tr>
          <td>Service Zone</td>
          <td>Wallagga Lixaa</td>
        </tr>
        <tr>
          <td>Issue Date</td>
          <td>15/03/2019</td>
        </tr>
      </tbody>
    </table>

    <div class="generated-date">
      Generated on: 2026-12-02 10:25:39
    </div>
  </div>
</body>
</html>
