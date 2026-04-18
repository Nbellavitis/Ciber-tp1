# Runbook de configuracion - Demo de reconocimiento externo (dos perfiles, sin OSINT)

## 1) Alcance y reglas del demo
- Objetivo: reconocimiento externo activo comparando dos perfiles de exposicion.
- Alcance permitido: solo activos propios/autorizados (`IP/FQDN` de tus dos targets).
- Fuera de alcance: OSINT, explotacion, brute force, post-explotacion.

## 2) Escenario recomendado (interesante y estable)
- `Perfil A (hardened/prod)`: minima superficie y mejor higiene de servicio.
- `Perfil B (exposed/staging)`: mas servicios publicados y mayor huella tecnica.
- Ventaja didactica: comparas resultados reales sin tocar Security Group en vivo.

### 2.1 Topologia sugerida
- Opcion 1 (recomendada): 2 EC2 separadas con Elastic IP.
- Opcion 2: 1 EC2 con dos subdominios/perfiles de puertos diferenciados.

### 2.2 Servicios sugeridos por perfil
- Perfil A (`TARGET_A`): `22`, `80`, `443`.
- Perfil B (`TARGET_B`): `22`, `80`, `443`, `3000`, `8080`, `9000` (opcional `1883`).

## 3) Preparacion de infraestructura AWS (pre-demo)
### 3.1 Security Groups fijos (NO cambiar durante presentacion)
- SG-Prod (Perfil A): abrir solo `22` (tu IP), `80`, `443`.
- SG-Staging (Perfil B): abrir `22` (tu IP), `80`, `443`, `3000`, `8080`, `9000`.
- Outbound: default allow all.

### 3.2 EC2 target - setup base
```bash
ssh -i "./clave-demo.pem" ubuntu@<IP_TARGET>
sudo apt update
sudo apt install -y nginx docker.io docker-compose-plugin python3
sudo systemctl enable --now nginx docker
```

### 3.3 Publicar servicios de ejemplo
En Perfil A deja solo Nginx (`80/443`) y SSH.

En Perfil B publica servicios adicionales (ejemplo):
```bash
# 8080: servicio simple
nohup python3 -m http.server 8080 --bind 0.0.0.0 >/tmp/http8080.log 2>&1 &

# 3000: gitea (ejemplo)
sudo docker run -d --name gitea -p 3000:3000 gitea/gitea:latest

# 9000: minio (ejemplo)
sudo docker run -d --name minio -p 9000:9000 -e MINIO_ROOT_USER=demo -e MINIO_ROOT_PASSWORD=demo12345 minio/minio server /data
```

## 4) Preparacion del equipo atacante
```bash
sudo apt update
sudo apt install -y nmap whatweb curl jq
```

```bash
rustscan --version
```

```bash
git clone --depth 1 https://github.com/drwetter/testssl.sh.git
```

## 5) Variables de trabajo
```bash
export TARGET_A="<IP_O_FQDN_PERFIL_A>"
export TARGET_B="<IP_O_FQDN_PERFIL_B>"
mkdir -p recon-output/A recon-output/B recon-output/diff
```

## 6) Flujo de demo en vivo (sin cambios infra)

### Paso 1: discovery rapido en ambos perfiles
```bash
rustscan -a "$TARGET_A" --ulimit 5000 -- -Pn -n --open | tee recon-output/A/01-rustscan.txt
rustscan -a "$TARGET_B" --ulimit 5000 -- -Pn -n --open | tee recon-output/B/01-rustscan.txt
```

### Paso 2: nmap de contexto con flags nuevos
```bash
nmap -Pn -n --top-ports 2000 --open --reason --min-rate 1500 --max-retries 2 "$TARGET_A" | tee recon-output/A/02-top2000.txt
nmap -Pn -n --top-ports 2000 --open --reason --min-rate 1500 --max-retries 2 "$TARGET_B" | tee recon-output/B/02-top2000.txt
```

### Paso 3: validacion profunda por perfil
Ajusta puertos segun discovery real.
```bash
nmap -Pn -n -sV -sC -p 22,80,443 --version-all --script-timeout 10s "$TARGET_A" | tee recon-output/A/03-deep-services.txt
nmap -Pn -n -sV -sC -p 22,80,443,3000,8080,9000 --version-all --script-timeout 10s "$TARGET_B" | tee recon-output/B/03-deep-services.txt
```

### Paso 4: enumeracion informativa NSE (sin vuln scan)
```bash
nmap -Pn -n -p 80,443 --script http-title,http-headers,ssl-cert "$TARGET_A" | tee recon-output/A/04-nse-info.txt
nmap -Pn -n -p 80,443,3000,8080,9000 --script banner,http-title,http-headers,ssl-cert "$TARGET_B" | tee recon-output/B/04-nse-info.txt
```

### Paso 5: recon web/TLS
```bash
whatweb "http://$TARGET_A" | tee recon-output/A/05-whatweb-http.txt
whatweb "https://$TARGET_A" | tee recon-output/A/06-whatweb-https.txt
curl -I "http://$TARGET_A" | tee recon-output/A/07-headers-http.txt
curl -k -I "https://$TARGET_A" | tee recon-output/A/08-headers-https.txt
./testssl.sh/testssl.sh --fast "$TARGET_A:443" | tee recon-output/A/09-testssl.txt
```

```bash
whatweb "http://$TARGET_B" | tee recon-output/B/05-whatweb-http.txt
whatweb "https://$TARGET_B" | tee recon-output/B/06-whatweb-https.txt
curl -I "http://$TARGET_B" | tee recon-output/B/07-headers-http.txt
curl -k -I "https://$TARGET_B" | tee recon-output/B/08-headers-https.txt
./testssl.sh/testssl.sh --fast "$TARGET_B:443" | tee recon-output/B/09-testssl.txt
```

### Paso 6: comparacion automatica (momento fuerte de la demo)
```bash
(diff -u recon-output/A/02-top2000.txt recon-output/B/02-top2000.txt || true) | tee recon-output/diff/puertos.diff
(diff -u recon-output/A/03-deep-services.txt recon-output/B/03-deep-services.txt || true) | tee recon-output/diff/servicios.diff
```

## 7) Bloque "cuando no funciona" sin tocar SG
### Escena A: falsos negativos por timing/rate
```bash
nmap -Pn -n --top-ports 2000 --open --reason --min-rate 2500 --max-retries 1 "$TARGET_B"
nmap -Pn -n --top-ports 2000 --open --reason --min-rate 300 --max-retries 4 "$TARGET_B"
```
- Mensaje: la precision depende de condiciones de red y tuning.

### Escena B: servicio inestable o no responde
- Simular app caida en `TARGET_B:3000` (apagada antes del ensayo) y mostrar impacto en inventario.
- Mensaje: recon externo es foto del momento, no verdad absoluta permanente.

## 8) Evidencia para PPT
- Guardar `recon-output/A/*`, `recon-output/B/*`, `recon-output/diff/*`.
- Capturar 8-10 screenshots maximo (incluyendo 2 de comparacion A vs B).
- Incluir una tabla final: `activo | puerto | evidencia | riesgo | accion`.

## 9) Riesgo y cumplimiento
- Ejecutar solo contra infra propia/autorizada.
- Declarar alcance al inicio.
- Evitar `--script vuln` y cualquier PoC de explotacion.

## 10) Detalle de herramientas
### `rustscan`
- Discovery rapido de puertos TCP; acelera fase inicial.

### `nmap`
- Validacion de estados, versiones, scripts NSE informativos.

### `whatweb`
- Fingerprint de tecnologias web y componentes visibles.

### `curl`
- Verificacion manual de headers/respuestas HTTP(S).

### `testssl.sh`
- Recon de postura TLS en modo resumido (`--fast`).

## 11) Flags clave para explicar en voz alta
- `-Pn`: evita depender de ping discovery.
- `-n`: no resuelve DNS, reduce ruido y tiempo.
- `--open`: enfoca salida en hallazgos utiles.
- `--reason`: muestra evidencia tecnica del estado.
- `--top-ports 2000`: equilibrio tiempo/cobertura.
- `--min-rate` y `--max-retries`: tuning de velocidad vs precision.
- `-sV`: detection de version de servicio.
- `-sC`: scripts default de enumeracion.
- `--version-all`: fingerprint mas completo.
- `--script-timeout 10s`: evita bloqueos en vivo.

## 12) Lectura de resultados
- `open`: servicio activo y accesible.
- `closed`: host responde, pero no hay listener.
- `filtered`: bloqueo/interferencia (ACL/firewall/ruta).
- Diferencias A vs B = evidencia directa de superficie de ataque.

## 13) Verificacion de no solapamiento con clases 3/4
- En clases aparece: `nmap -p-`, `-A`, `-sV`, `--script vuln`, Nessus/Greenbone.
- En esta demo se enfatiza: comparacion de perfiles + `--reason`, `--open`, `--min-rate`, `--max-retries`, `--version-all`, `--script-timeout`, NSE informativos no-vuln.

## 14) Plan B offline
- Tener carpeta `recon-output/` ya poblada y capturas preparadas.
- Llevar 2 bloques de salida preguardada (Perfil A y Perfil B) para comparar aun sin internet.
