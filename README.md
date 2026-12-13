# Java RMI and SOAP Labs

These labs cover distributed systems and Java web development, including Java Remote Method Invocation (RMI), JSP, JAX-WS SOAP services, and coordinated load testing. I completed them for **Sistemas de Comercio Electrónico** at **ITAM**, taught by **Maestro Rafael Gamboa**. The [E-Commerce Final Project](https://github.com/DiegoHuesos/java-ee-online-bookstore-project) builds on these exercises with an online bookstore, inventory, payments, and shipping.

| Exercise | What it demonstrates |
| --- | --- |
| `HolaMundo.java` | Compiling and running a Java console program. |
| [rmi_tut](rmi_tut/rmi_tut) | A client looks up a remote object and calls its greeting method repeatedly. |
| [tstRMI](tstRMI/tstRMI) | Remote arithmetic, coordinated clients, and load-testing exercises. |
| [SimpleRMIAutonomo](SimpleRMIAutonomo) | Batch launchers and a packaged RMI load-testing example. |
| [MiPrimerSitioWeb](MiPrimerSitioWeb) and [PojoWsSumas](PojoWsSumas) | A JSP web exercise, a JAX-WS SOAP service for addition, and a Java client generated from its WSDL contract. |

## Start from a clean clone

Use Windows PowerShell and JDK 8 on your PATH. The SOAP example uses `wsimport` and JAX-WS from that JDK. Run the following from the repository root after cloning.

```powershell
git clone https://github.com/DiegoHuesos/java-rmi-soap-coursework.git
Set-Location java-rmi-soap-coursework
javac -version
$build = Join-Path $env:TEMP 'ecommerce-coursework'
New-Item -ItemType Directory -Force -Path "$build/rmi","$build/soap" | Out-Null
```

### Run the Java RMI example

The registry maps the name `Hola` to a remote object exported by the server. The client looks up that name and calls `sayHello()` through the returned stub. Start the registry and server in one JVM using this small launcher. Port `1099` must be free.

```powershell
@'
public class RunRmi {
    public static void main(String[] args) throws Exception {
        java.rmi.registry.LocateRegistry.createRegistry(1099);
        Server.main(args);
    }
}
'@ | Set-Content -Encoding ascii "$build/RunRmi.java"

$sources = Get-ChildItem rmi_tut/rmi_tut -Filter '*.java'
javac -d "$build/rmi" $sources.FullName "$build/RunRmi.java"
java '-Djava.rmi.server.hostname=127.0.0.1' -cp "$build/rmi" RunRmi
```

Once the server prints `Server ready`, open a second PowerShell window and run the client. It prints 20,000 numbered responses. Press **Ctrl+C** in the server window when finished.

```powershell
$build = Join-Path $env:TEMP 'ecommerce-coursework'
java -cp "$build/rmi" Client 127.0.0.1
```

The tutorial returned all 20,000 responses in a clean-clone test. A separate check of the `tstRMI` server verified that its remote `suma(2, 3)` call returned `5`.

### Run the SOAP addition example

Publish the existing `WSsumas` class on localhost with JDK 8. This runs the SOAP service independently of the JSP app and the bundled GlassFish distribution.

```powershell
@'
import javax.xml.ws.Endpoint;
import wssumas.WSsumas;

public class RunSoap {
    public static void main(String[] args) {
        Endpoint.publish("http://127.0.0.1:19081/sumas", new WSsumas());
    }
}
'@ | Set-Content -Encoding ascii "$build/RunSoap.java"

javac -d "$build/soap" MiPrimerSitioWeb/src/java/wssumas/WSsumas.java "$build/RunSoap.java"
java -cp "$build/soap" RunSoap
```

With the service running, open a second PowerShell window in the repository root. Generate the proxy from the local WSDL so the client uses the local endpoint instead of the old address recorded in the NetBeans project.

```powershell
$build = Join-Path $env:TEMP 'ecommerce-coursework'
wsimport -quiet -d "$build/soap" 'http://127.0.0.1:19081/sumas?wsdl'
javac -cp "$build/soap" -d "$build/soap" PojoWsSumas/src/pojowssumas/PojoWsSumas.java
java -cp "$build/soap" pojowssumas.PojoWsSumas
```

The client prints the sum of two randomly chosen integers. One verified run printed `La suma de -8 y 161 es 153`. Press **Ctrl+C** in the service window when finished. The GlassFish/JSP deployment and the full RMI load tests were not part of these checks.
