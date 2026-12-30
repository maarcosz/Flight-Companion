<p align="center">
  <a href="https://github.com/maarcosz/Flight-Companion/releases/latest/download/Instalar-FlightCompanion.exe"><img src="media/download.png" width="100%" alt="Flight Companion · Download Windows installer / Descargar instalador de Windows"></a>
</p>

<p align="center">
  <a href="https://github.com/maarcosz/Flight-Companion/releases/latest/download/Instalar-FlightCompanion.exe"><strong>⬇ Download .exe · Descargar instalador .exe</strong></a>
  &nbsp; · &nbsp; <a href="#english">English</a> &nbsp; · &nbsp; <a href="#español">Español</a>
</p>

<p align="center">
  <strong>Windows 10 / 11</strong> &nbsp; · &nbsp; 18 flight phases / fases &nbsp; · &nbsp; 37 phrases / frases &nbsp; · &nbsp; v0.2.1
</p>

![IFR clearance example with separate planned and assigned values · Ejemplo de autorización IFR con datos previstos y asignados](media/ifr.png)

## English

**Learn ATC phraseology one call at a time.** Flight Companion helps you practise what to say and what to read back at each stage of a simulated IFR flight. Start with a radio check, then work your way through clearance, taxi, takeoff and landing. Repeat any phase at your own pace. Import the latest SimBrief flight plan or enter the flight manually. As the controller speaks, fill in the assigned values and watch the readback update.

In the screenshot, SimBrief suggests runway **36L**. The pilot has entered **36R**. Only the assigned runway appears in the readback. A missing or invalid field blocks copying that call.

### First flight

1. Download the [Windows installer](https://github.com/maarcosz/Flight-Companion/releases/latest/download/Instalar-FlightCompanion.exe). Close any running copy, install and open **Flight Companion** using the new desktop shortcut or the Start menu. Requires .NET Framework 4.8. The installer is unsigned.
2. In **Preparación**, enter your SimBrief username or Pilot ID and select **Importar OFP**. To practise offline, enter your callsign, aircraft and airports manually.
3. Review the spoken names. Select **Autorización IFR** and enter the clearance. Tap a planned value only if ATC confirmed it.
4. Use **IVAO** to request a controller and ATIS snapshot. Check the timestamp and actual coverage. The app never transmits or tunes your radio.

The interface is in Spanish. The **ES** control switches the calls between Spanish, English and both languages. English and phonetic guidance are experimental. The gear menu includes compact view and light mode. The pin keeps the window on top.

## Español

**Aprende fraseología ATC de forma sencilla, paso a paso.** Flight Companion te ayuda a practicar qué decir y cómo repetir las instrucciones del controlador en cada fase de un vuelo IFR simulado. Empieza por la prueba de radio y avanza hasta el aterrizaje. Puedes repetir cada fase a tu ritmo. Importa tu último plan de SimBrief o prepara el vuelo a mano. La colación se actualiza mientras escribes lo que recibes del controlador.

En la captura, SimBrief propone la pista **36L** y el piloto ha introducido **36R**. La colación muestra la pista asignada. Si falta un dato o su formato es incorrecto, se bloquea la copia de esa frase.

### Primer vuelo

1. Descarga el [instalador de Windows](https://github.com/maarcosz/Flight-Companion/releases/latest/download/Instalar-FlightCompanion.exe). Cierra la versión anterior, instala y abre **Flight Companion** desde el nuevo acceso directo del escritorio o desde Inicio. Requiere .NET Framework 4.8. El instalador no tiene firma digital.
2. En **Preparación**, introduce tu usuario o Pilot ID de SimBrief y pulsa **Importar OFP**. Para practicar sin conexión, escribe el indicativo, el avión y los aeropuertos a mano.
3. Revisa los nombres de radio. En **Autorización IFR**, introduce las instrucciones recibidas. Pulsa una previsión solo si ATC la confirma.
4. Pulsa **IVAO** para consultar controladores y ATIS. Comprueba la hora y la cobertura real. La aplicación nunca transmite ni cambia la frecuencia de la radio.

El botón **ES** alterna las comunicaciones entre español, inglés y ambos idiomas. El inglés y la guía fonética son experimentales. El engranaje permite activar la ventana compacta o el tema claro. La chincheta mantiene la aplicación encima.

### Shortcuts / Atajos

| Key / Tecla | English | Español |
|---|---|---|
| Alt + ← / → | Previous or next phase | Fase anterior o siguiente |
| Ctrl + Enter | Next call | Siguiente frase |
| F2 | Quick calls | Frases rápidas |
| F3 | History | Historial |
| F4 | Copy selected call | Copiar frase seleccionada |

### Data / Datos

The flight, SimBrief ID, notes and up to 150 history entries are saved locally in plain text. Importing another plan replaces the session after confirmation. The SimBrief and IVAO requests are manual.

El vuelo, el ID de SimBrief, las notas y hasta 150 entradas del historial se guardan en texto local. Importar otro plan sustituye la sesión tras confirmación. Las consultas a SimBrief e IVAO son manuales.

Local file / Archivo local · `%LOCALAPPDATA%\IVAOCompanion\flight.json`

### Support

Star the project on GitHub or [report an issue](https://github.com/maarcosz/Flight-Companion/issues). Please leave out personal details and flight IDs.

Apoya el proyecto con una estrella en GitHub o [informa de un problema](https://github.com/maarcosz/Flight-Companion/issues). Evita incluir datos personales e identificadores de vuelo.

**Flight simulation only. Independent project, unaffiliated with IVAO or Navigraph.**<br>
**Solo para simulación. Proyecto independiente sin afiliación con IVAO ni Navigraph.**

[@maarcosz](https://github.com/maarcosz)
