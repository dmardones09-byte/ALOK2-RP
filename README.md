---
description: Documentación mínima del servidor FiveM
icon: server
layout:
  width: wide
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: true
  outline:
    visible: false
  pagination:
    visible: false
  metadata:
    visible: false
  tags:
    visible: true
---

# Servidor FiveM

## Descripción

Documentación mínima para configurar e iniciar un servidor FiveM.

## Requisitos

- Windows o Linux con FiveM Server instalado.
- Una copia de `server.cfg` en la carpeta raíz del servidor.
- Recursos (`resources/`) con scripts y configuraciones necesarios.
- Base de datos MySQL o MariaDB si usas un framework como ESX o QB.

## Instalación básica

1. Clona o copia este repositorio en la carpeta del servidor FiveM.
2. Verifica que exista la carpeta `resources/`.
3. Agrega tus recursos de servidor dentro de `resources/`.
4. Asegúrate de tener `server.cfg` en la raíz del servidor.

## Configuración del servidor

En `server.cfg`, define al menos:

```cfg
endpoint_add_tcp "0.0.0.0:30120"
endpoint_add_udp "0.0.0.0:30120"

# Nombre del servidor
sv_hostname "ALOK2-RP"

# Licencia de FiveM
sv_licenseKey "TU_LICENSE_KEY"

# Recursos
ensure mapmanager
ensure chat
ensure spawnmanager
ensure sessionmanager
ensure basic-gamemode
ensure hardcap
ensure scoreboard

# Añade aquí tus recursos personalizados
ensure es_extended
ensure qb-core
ensure [tu-recurso]
```

Cambia `TU_LICENSE_KEY` por tu licencia de FiveM.

## Iniciar el servidor

1. Abre una terminal en la carpeta raíz del servidor.
2. Ejecuta el binario de FiveM o el script de inicio adecuado.

Por ejemplo, en Windows:

```powershell
cd C:\ruta\a\tu\servidor
.
run.cmd +exec server.cfg
```

En Linux:

```bash
cd /ruta/a/tu/servidor
bash run.sh +exec server.cfg
```

## Recursos y estructura recomendada

- `resources/[local]/` o `resources/[esx]/` para recursos locales.
- `resources/[qb]/` para los recursos de QB-Core.
- `server.cfg` para cargar y priorizar recursos.
- `__resource.lua` o `fxmanifest.lua` en cada recurso.

## Notas rápidas

- Usa `ensure` para cargar recursos automáticamente al iniciar.
- Para cambios en `server.cfg`, reinicia el servidor.
- Si usas base de datos, revisa conexiones en `server.cfg` y archivos de configuración del framework.

## Soporte

- Verifica los logs de la consola para errores al iniciar.
- Revisa los archivos `server.log` y `citizen.log` si existen.
- Asegúrate de que todos los recursos requeridos estén presentes y no haya rutas rotas.

For Python, make sure `requests` is available in your environment.

</details>

<button type="button" class="button primary" data-action="ask" data-icon="gitbook-assistant">Explain what's happening...</button>
{% endhint %}

With your first request done, use the guides for deeper setup and the API reference for endpoints and parameters.

<a href="https://app.gitbook.com/s/yE16Xb3IemPxJWydtPOj/getting-started" class="button primary" data-icon="rocket-launch">Get started</a> <a href="https://app.gitbook.com/o/DaDQkGCM7r2TghFSBFLQ/s/M9ty6FYa3j98VSBHF9LN/" class="button secondary" data-icon="terminal">API reference</a>

&#x20;

&#x20;
{% endcolumn %}

{% column width="50%" %}
{% stepper %}
{% step %}
#### Create your API key

Set up your account, then generate an API key for local testing and your first integration.

<a href="http://app.gitbook.com/join" class="button primary">Sign up</a><a href="http://app.gitbook.com/join" class="button secondary">Log in</a>
{% endstep %}

{% step %}
#### Make your first request

Pick a language below, replace `YOUR_API_KEY`, and run.

{% tabs %}
{% tab title="JavaScript" %}
{% code overflow="wrap" %}
```javascript
// Import the SDK
import ExampleAPI from "example-api";

// Initialize the client
const client = new ExampleAPI({ apiKey: "YOUR_API_KEY" });

// Send your first message
const response = await client.messages.send({
  message: "Hello, world!"
});
```
{% endcode %}
{% endtab %}

{% tab title="Python" %}
{% code overflow="wrap" %}
```python
import requests

response = requests.post(
    "https://api.example.com/messages",
    headers={
        "Authorization": "Bearer YOUR_API_KEY",
        "Content-Type": "application/json",
    },
    json={
        "message": "Hello, world!"
    },
)

print(response.json())
```
{% endcode %}
{% endtab %}

{% tab title="cURL" %}
{% code overflow="wrap" %}
```bash
curl -X POST https://api.example.com/messages \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "message": "Hello, world!"
  }'
```
{% endcode %}
{% endtab %}

{% tab title="Go" %}
{% code overflow="wrap" expandable="true" %}
```go
package main

import (
    "bytes"
    "fmt"
    "io"
    "net/http"
)

func main() {
    body := []byte(`{"message":"Hello, world!"}`)

    req, err := http.NewRequest("POST", "https://api.example.com/messages", bytes.NewBuffer(body))
    if err != nil {
        panic(err)
    }

    req.Header.Set("Authorization", "Bearer YOUR_API_KEY")
    req.Header.Set("Content-Type", "application/json")

    resp, err := http.DefaultClient.Do(req)
    if err != nil {
        panic(err)
    }
    defer resp.Body.Close()

    responseBody, err := io.ReadAll(resp.Body)
    if err != nil {
        panic(err)
    }

    fmt.Println(string(responseBody))
}
```
{% endcode %}
{% endtab %}
{% endtabs %}
{% endstep %}

{% step %}
#### Parse the response

If the request succeeds, you should get a response like this:

{% code title="response.json" overflow="wrap" %}
```json
{
  "id": "msg_1234567890",
  "message": "Hello, world!",
  "status": "queued",
  "createdAt": "2026-01-01T12:00:00Z"
}
```
{% endcode %}
{% endstep %}
{% endstepper %}
{% endcolumn %}
{% endcolumns %}

&#x20;

&#x20;

{% columns %}
{% column width="50%" %}
<figure><img src="https://gitbookio.github.io/onboarding-template-images/placeholder.png" alt=""><figcaption></figcaption></figure>
{% endcolumn %}

{% column width="50%" valign="middle" %}
## Learn more about the developer platform

Read guides, watch tutorials, and learn more about working with the developer platform and integrating it with your own stack.

<a href="https://app.gitbook.com/o/DaDQkGCM7r2TghFSBFLQ/s/rBHPLaxmpwZv1eMYtJSj/" class="button primary" data-icon="book-open">Guides</a> <a href="https://app.gitbook.com/o/DaDQkGCM7r2TghFSBFLQ/s/yE16Xb3IemPxJWydtPOj/" class="button secondary" data-icon="book">Documentation</a>
{% endcolumn %}
{% endcolumns %}

&#x20;

&#x20;

<h2 align="center">Join a community of over 3,000 developers</h2>

<p align="center">Join our Discord community or create your first PR in just a few steps.</p>

<table data-card-size="large" data-view="cards"><thead><tr><th></th><th></th><th></th><th></th><th data-hidden data-card-cover data-type="files"></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><h4><i class="fa-discord">:discord:</i></h4></td><td><strong>Discord community</strong></td><td>Join our Discord community to post questions, get help, and share resources with over 3,000 like-minded developers.</td><td><a href="https://www.gitbook.com/" class="button secondary">Join Discord</a></td><td></td><td><a href="https://www.gitbook.com/">https://www.gitbook.com/</a></td></tr><tr><td><h4><i class="fa-github">:github:</i></h4></td><td><strong>GitHub</strong></td><td>Our product is 100% open source and built by developers just like you. Head to our GitHub repository to learn how to submit your first PR.</td><td><a href="https://github.com/GitbookIO/gitbook-templates" class="button secondary">Submit a PR</a></td><td></td><td><a href="https://www.gitbook.com/">https://www.gitbook.com/</a></td></tr></tbody></table>

&#x20;
