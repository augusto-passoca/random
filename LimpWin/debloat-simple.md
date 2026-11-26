====================================================================
           COLA DE BANCADA COMPLETA - DEBLOAT WINDOWS 10
====================================================================
NOTA: Abrir o PowerShell como ADMINISTRADOR no PC do cliente.


--------------------------------------------------------------------
1. ETAPA INICIAL: REMOVER BLOATWARES (Lixo sem quebrar o básico)
--------------------------------------------------------------------
Get-AppxPackage -AllUsers | Where-Object {$_.Name -match "BingNews|BingWeather|GetHelp|Getstarted|MicrosoftOfficeHub|MicrosoftSolitaireCollection|People|SkypeApp|To Do|FeedbackHub|SoundRecorder|3DBuilder|ZuneVideo|ZuneMusic"} | Remove-AppxPackage -ErrorAction SilentlyContinue


--------------------------------------------------------------------
2. CORRIGIR DISCO 100% E DESATIVAR TELEMETRIA BÁSICA
--------------------------------------------------------------------
Set-Service -Name "SysMain" -StartupType Manual -Status Stopped

Set-ItemProperty -Path "HKLM:\SOFTWARE\Policies\Microsoft\Windows\DataCollection" -Name "AllowTelemetry" -Type DWord -Value 0


--------------------------------------------------------------------
3. ETAPA AVANÇADA: DESATIVAR SERVIÇOS INÚTEIS DE SEGUNDO PLANO
--------------------------------------------------------------------
# Diagnóstico, Rastreamento e Erros
Set-Service -Name "DiagTrack" -StartupType Disabled -Status Stopped
Set-Service -Name "dmwappushservice" -StartupType Disabled -Status Stopped
Set-Service -Name "WerSvc" -StartupType Manual -Status Stopped
Set-Service -Name "MapsBroker" -StartupType Disabled -Status Stopped


--------------------------------------------------------------------
4. DESINSTALAR ONEDRIVE (Se o cliente não usa nuvem)
--------------------------------------------------------------------
Stop-Process -Name "OneDrive" -ErrorAction SilentlyContinue

if (Test-Path "$env:systemroot\System32\OneDriveSetup.exe") {
    Start-Process "$env:systemroot\System32\OneDriveSetup.exe" "/uninstall" -Wait
}
if (Test-Path "$env:systemroot\SysWOW64\OneDriveSetup.exe") {
    Start-Process "$env:systemroot\SysWOW64\OneDriveSetup.exe" "/uninstall" -Wait
}


--------------------------------------------------------------------
5. ATIVAR PLANO DE ENERGIA (ALTO DESEMPENHO)
--------------------------------------------------------------------
powercfg /s 8c5e7fda-e8bf-4a96-9a15-71620d24216e


--------------------------------------------------------------------
6. LIMPEZA DE ARQUIVOS TEMPORÁRIOS E CACHE DE ATUALIZAÇÃO
--------------------------------------------------------------------
Remove-Item -Path "$env:TEMP\*" -Recurse -Force -ErrorAction SilentlyContinue
Remove-Item -Path "C:\Windows\Temp\*" -Recurse -Force -ErrorAction SilentlyContinue

Stop-Service -Name "wuauserv" -Force -ErrorAction SilentlyContinue
Remove-Item -Path "C:\Windows\SoftwareDistribution\Download\*" -Recurse -Force -ErrorAction SilentlyContinue
Start-Service -Name "wuauserv" -ErrorAction SilentlyContinue


--------------------------------------------------------------------
7. INSTALAR PROGRAMAS BÁSICOS EM LOTE (Chrome, VLC, WinRAR)
--------------------------------------------------------------------
winget install Google.Chrome VideoLAN.VLC RARLab.WinRAR --accept-package-agreements --accept-source-agreements


--------------------------------------------------------------------
8. ATIVAÇÃO RÁPIDA (Script MAS - Microsoft Activation Scripts)
--------------------------------------------------------------------
irm https://get.activated.win | iex


--------------------------------------------------------------------
9. AJUSTES VISUAIS E INICIALIZAÇÃO (Manuais)
--------------------------------------------------------------------
A) Ajustes Visuais:
   1. Pressione Win + R -> digite: sysdm.cpl -> Enter.
   2. Aba "Avançado" -> Botão "Configurações" em Desempenho.
   3. Selecione "Ajustar para obter um melhor desempenho".
   4. Marque APENAS 2 caixas:
      [x] Mostrar miniaturas em vez de ícones
      [x] Usar fontes de tela com cantos arredondados (ou Suavizar bordas)
   5. Clique em Aplicar e OK.

B) Inicialização do Sistema:
   1. Pressione Ctrl + Shift + Esc (Gerenciador de Tarefas).
   2. Vá na aba "Inicializar".
   3. Desabilite tudo que for desnecessário (Skype, Teams, cortinas de fabricantes).

====================================================================

