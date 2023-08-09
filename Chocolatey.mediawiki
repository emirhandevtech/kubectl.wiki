[Chocolatey](https://chocolatey.org/)

Yükleme yapabilmek için PowerShell'i admin olarak açmamız gerek.

İlk olarak Policy'de düzenleme yapmalısınız.Tüm değişiklikler için 'A' seçilir.
 `Set-ExecutionPolicy AllSigned `

install
`Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))`

Kontrol için "choco -?" kullanabilirsiniz.