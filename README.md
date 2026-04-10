# .github-workflows-rdp.yml
rdl gratis
name: Bikin RDP Gratis

on: [push]

jobs:
  build:
    runs-on: windows-latest

    steps:
    - name: Jalankan Windows
      uses: actions/checkout@v2
      
    - name: Install RDP
      run: |
        echo ${{ secrets.PASSWORD }} | net user administrator /active:yes
        net user administrator ${{ secrets.PASSWORD }}
        net localgroup administrators administrator /add
        
    - name: Hubungkan ke Ngrok
      uses: ilhamanoryan/ngrok@v2.0.0
      with:
        authtoken: ${{ secrets.NGROK_TOKEN }}
        proto: tcp
        addr: 3389
        
