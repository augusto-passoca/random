# 🚀 Guia Avançado de Bancada - Debloat, Reparo e Otimização Windows 10/11

> ⚠️ **Pré-requisito:** Execute o **Windows Terminal / PowerShell como Administrador**.
> 💡 **Dica de Segurança:** Antes de rodar alterações profundas, crie um ponto de restauração rápido:
> `Checkpoint-Computer -Description "Pre-Otimizacao" -RestorePointType "MODIFY_SETTINGS"`

---

### 1. Diagnóstico de Hardware, Bateria e Licença OEM
Antes de mexer no sistema, verifique a saúde do disco, bateria (notebooks) e a chave original gravada na BIOS.

```powershell
# Ver chave original do Windows gravada na placa-mãe (OEM)
(Get-CimInstance -ClassName SoftwareLicensingService).OA3xOriginalProductKey

# Verificar status de saúde física dos discos (SSD/HD)
Get-PhysicalDisk | Select-Object FriendlyName, MediaType, HealthStatus, OperationalStatus

# Gerar relatório detalhado de saúde da bateria na Área de Trabalho (Notebooks)
powercfg /batteryreport /output "$env:USERPROFILE\Desktop\bateria.html"
```

---

### 2. Reparo Profundo da Imagem do Sistema (DISM + SFC)
Corrige arquivos corrompidos do Windows e limpa componentes obsoletos do WinSxS antes de otimizar.

```powershell
# Verifica e restaura a saúde da imagem do Windows
DISM /Online /Cleanup-Image /RestoreHealth

# Verifica e repara arquivos protegidos do sistema
sfc /scannow

# Limpeza profunda de atualizações antigas (Libera vários GBs no disco C:)
Dism.exe /online /Cleanup-Image /StartComponentCleanup /ResetBase
```

---

### 3. Debloat Profundo (Usuários Atuais + Novos Usuários)
Diferente do `Remove-AppxPackage` comum, o `Remove-AppxProvisionedPackage` impede que os bloatwares voltem quando um novo usuário for criado no PC.

```powershell
$Bloatware = @(
    "Microsoft.BingNews",
    "Microsoft.BingWeather",
    "Microsoft.GetHelp",
    "Microsoft.Getstarted",
    "Microsoft.MicrosoftOfficeHub",
    "Microsoft.MicrosoftSolitaireCollection",
    "Microsoft.People",
    "Microsoft.SkypeApp",
    "Microsoft.Todos",
    "Microsoft.WindowsFeedbackHub",
    "Microsoft.WindowsSoundRecorder",
    "Microsoft.3DBuilder",
    "Microsoft.ZuneVideo",
    "Microsoft.ZuneMusic",
    "Microsoft.XboxApp",
    "Microsoft.XboxGamingOverlay",
    "Microsoft.YourPhone",
    "Clipchamp.Clipchamp"
)

foreach ($App in$Bloatware) {
    Get-AppxPackage -Name $App -AllUsers | Remove-AppxPackage -ErrorAction SilentlyContinue
    Get-AppxProvisionedPackage -Online | Where-Object DisplayName -Like $App | Remove-AppxProvisionedPackage -Online -ErrorAction SilentlyContinue
}
```

---

### 4. Privacidade, Telemetria e Registro (Tweaks de Baixo Nível)
Desativa telemetria via registro, bloqueia sugestões/anúncios no Menu Iniciar e desativa o histórico de atividades.

```powershell
# Desativar Telemetria
Set-ItemProperty -Path "HKLM:\SOFTWARE\Policies\Microsoft\Windows\DataCollection" -Name "AllowTelemetry" -Type DWord -Value 0

# Desativar ID de Anúncios e Rastreamento de Apps
New-Item -Path "HKCU:\Software\Microsoft\Windows\CurrentVersion\AdvertisingInfo" -Force | Out-Null
Set-ItemProperty -Path "HKCU:\Software\Microsoft\Windows\CurrentVersion\AdvertisingInfo" -Name "Enabled" -Type DWord -Value 0

# Desativar Histórico de Atividades (Timeline)
Set-ItemProperty -Path "HKLM:\SOFTWARE\Policies\Microsoft\Windows\System" -Name "PublishUserActivities" -Type DWord -Value 0

# Desativar Apps em Segundo Plano globalmente (Melhora muito o uso de RAM/CPU)
New-Item -Path "HKCU:\Software\Microsoft\Windows\CurrentVersion\BackgroundAccessApplications" -Force | Out-Null
Set-ItemProperty -Path "HKCU:\Software\Microsoft\Windows\CurrentVersion\BackgroundAccessApplications" -Name "GlobalUserDisabled" -Type DWord -Value 1
```

---

### 5. Otimização de Serviços, Hibernação e Armazenamento
Ajusta serviços pesados, libera espaço desativando a hibernação (em desktops) e força o TRIM no SSD.

```powershell
# Desativar serviços desnecessários
$Services = @("DiagTrack", "dmwappushservice", "MapsBroker", "RetailDemo", "Fax")
foreach ($Svc in$Services) {
    Set-Service -Name $Svc -StartupType Disabled -Status Stopped -ErrorAction SilentlyContinue
}
Set-Service -Name "SysMain" -StartupType Manual -Status Stopped -ErrorAction SilentlyContinue
Set-Service -Name "WerSvc" -StartupType Manual -Status Stopped -ErrorAction SilentlyContinue

# Desativar Hibernação (Libera de 3GB a 8GB do arquivo hiberfil.sys — Use apenas em Desktops!)
powercfg -h off

# Forçar otimização/TRIM na unidade C:
Optimize-Volume -DriveLetter C -ReTrim -Verbose
```

---

### 6. Remoção Completa do OneDrive *(Opcional)*
Encerra o processo, desinstala o binário e remove o ícone do Explorador de Arquivos.

```powershell
Stop-Process -Name "OneDrive" -Force -ErrorAction SilentlyContinue

if (Test-Path "$env:systemroot\System32\OneDriveSetup.exe") {
    Start-Process "$env:systemroot\System32\OneDriveSetup.exe" "/uninstall" -Wait
}
if (Test-Path "$env:systemroot\SysWOW64\OneDriveSetup.exe") {
    Start-Process "$env:systemroot\SysWOW64\OneDriveSetup.exe" "/uninstall" -Wait
}

# Remove pastas residuais
Remove-Item -Path "$env:USERPROFILE\OneDrive" -Recurse -Force -ErrorAction SilentlyContinue
Remove-Item -Path "$env:LOCALAPPDATA\Microsoft\OneDrive" -Recurse -Force -ErrorAction SilentlyContinue
```

---

### 7. Plano de Energia (Desempenho Máximo Oculto)
Desbloqueia e ativa o plano oculto **Desempenho Máximo** (*Ultimate Performance*) do Windows.

```powershell
powercfg -duplicatescheme e9a42b02-d5df-448d-aa00-03f14749eb61
powercfg /