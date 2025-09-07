- Run locally: app.run(port=8050)
- Run in Colab: 
  from pyngrok import ngrok
  public_url = ngrok.connect(8050)
  print(public_url)
- Features:
  - Dropdown to select forecast model
  - Slider to adjust forecast horizon
  - Apply promotion/holiday scenario
  - View recommended inventory
