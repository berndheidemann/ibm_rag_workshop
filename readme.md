# Workshop RAG
Dieser Workshop ist ein Hands-On Workshop zur Implementierung des dazu notwendigen RAG-Patterns und beinhaltet das Aufsetzen einer Vektordatenbank sowie die Verwendung eines LLM als Inferencing Service. Auf Basis der von der Vektordatenbank gelieferten Suchergebnisse kann mit einem LLM eine Antwort generiert werden. Der Workshop ist in Python geschrieben und nutzt Flask als Web-Framework. 

## Getting Started
Das vollständige lauffähige Beispiel ist unter `flask_chatbot.ipynb` zu finden. Vor der Ausführung müssen einige Dinge angepasst werden. 

1. Im Ordner `templates` muss diese Zeile angepasst werden:

```javascript
const streamUrl = 'https://jhub.szut.dev/user/USERNAME/proxy/PORT/stream';
```

Der Benutzername und der Port müssen auf die korrekten Werte gesetztwerden. Der Port ist der Port, auf dem der Flask-Server läuft. Der Benutzername ist der Name des JupyterHub-Benutzers, unter dem der Server läuft. 

2. In der Datei `flask_chatbot.ipynb` muss der Port auf eine freie Portnummer gesetzt werden (die kein anderer Teilnehmer hat). Eine beliebige Zahl zwischen 5000 und 6000 sollte funktionieren.

3. Anpassung der genutzten Grafikkarte. In der zweiten Zelle von `flask_chatbot.ipynb` muss die Zeile  

    ```python
    DEVICE = torch.device("cuda:2")
    ```

    dahingehend angepasst werden, dass Grafikkarte 0, 1, 2 oder 3 genutzt wird.

    Die aktuelle Auslastung der Grafikkarten kann mit dem Befehl  

    ```terminal
    nvitop
    ```

    eingesehen werden.

3. Alle Zellen der Datei `flask_chatbot.ipynb` müssen ausgeführt werden.

4. Aufruf des Chatbots








