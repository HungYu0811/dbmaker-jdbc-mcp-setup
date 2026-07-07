# Connecting an LLM to a DBMaker Database via JDBC MCP SERVER

> This document records the setup and debugging process for connecting a DBMaker database using [OpenLinkSoftware/mcp-jdbc-server](https://github.com/OpenLinkSoftware/mcp-jdbc-server). Copyright of the original code belongs to the original author; this document only shares environment setup and troubleshooting notes, and does not include the original project's source code.

**OS:** AlmaLinux 8.9 (Midnight Oncilla)
**DBMaker:** 5.4.8 bundle (#32453, 20260701)
**AI Client:** Claude Desktop
**MCP Server:** [OpenLinkSoftware/mcp-jdbc-server](https://github.com/OpenLinkSoftware/mcp-jdbc-server)

⚠️ **Security note**: In the examples below, the database password field is left blank, which is only suitable for internal testing environments. For production environments, always set a password and consider restricting the database to local-only connections.

---

## 1. JDBC Environment

Per the GitHub project description, this tool requires Java 21 or above.

### 1. Check the Java version

```bash
java --version
```
```
openjdk 21.0.11 2026-04-21 LTS
OpenJDK Runtime Environment (Red_Hat-21.0.11.0.10-1) (build 21.0.11+10-LTS)
OpenJDK 64-Bit Server VM (Red_Hat-21.0.11.0.10-1) (build 21.0.11+10-LTS, mixed mode, sharing)
```

### 2. If the Java version is insufficient, upgrade it (commands vary by Linux distribution)

```bash
dnf install -y java-21-openjdk
```

### 3. If an older Java version already exists, switch to the new version

```bash
alternatives --config java
```

```
There are 3 programs which provide 'java'.

  Selection    Command
  -----------------------------------------------
   1           java-1.8.0-openjdk.x86_64
   + 2         java-17-openjdk.x86_64
     3         java-21-openjdk.x86_64

Enter to keep the current selection[+], or type selection number: 3
```

### 4. Verify the Java version again

```bash
java --version
```
```
openjdk 21.0.11 2026-04-21 LTS
OpenJDK Runtime Environment (Red_Hat-21.0.11.0.10-1) (build 21.0.11+10-LTS)
OpenJDK 64-Bit Server VM (Red_Hat-21.0.11.0.10-1) (build 21.0.11+10-LTS, mixed mode, sharing)
```

---

## 2. Create a Dedicated MCP User Account

### 1. As root, create a new user (the name is not fixed — `mcpdev` is used here as an example)

```bash
useradd -m mcpdev
```

### 2. Confirm the home directory exists

```bash
ls /home/mcpdev
```

### 3. Switch to the mcpdev user

```bash
su -l mcpdev
```

---

## 3. Download MCP JDBC Server

```bash
git clone https://github.com/OpenLinkSoftware/mcp-jdbc-server
cd mcp-jdbc-server
```

### 1. Edit the `.env` file

For details, refer to [DBMaker Type4 JDBC Reference Guide](https://www.dbmaker.com.tw/pdf/DBMakerType4JDBCReferenceGuide.pdf), section 3 "Connecting to a database".

```
jdbc.url=jdbc:dbmaker:type4://<YOUR DBMAKER SERVER IP>:<YOUR DBMAKER PORT NUMBER>/MYDB
jdbc.user=SYSADM
jdbc.password=
```

The original last line, `jdbc.api_key=sk-xxx`, is an OpenLink-specific AI Layer key that DBMaker does not use — you can leave it blank or delete the line entirely.

### 2. Run a test — the output below indicates the MCP server started successfully

(`/path/to/dbmaker/bundle/dmjdbct4.jar` is the DBMaker Type 4 JDBC driver on your device — adjust the path to match your environment)

```bash
java -cp "MCPServer-1.0.0-runner.jar:/path/to/dbmaker/bundle/dmjdbct4.jar" io.quarkus.runner.GeneratedMain
```

```
__  ____  __  _____   ___  __ ____  ______
 --/ __ \/ / / / _ | / _ \/ //_/ / / / __/
 -/ /_/ / /_/ / __ |/ , _/ ,< / /_/ /\ \
--\___\_\____/_/ |_/_/|_/_/|_|\____/___/
INFO  [io.quarkus] MCPServer 1.0.0 on JVM (powered by Quarkus 3.20.0) started
```

---

## 4. Generate an SSH Key on Windows (so the AI can SSH into Linux without a password)

### 1. Generate the key pair (press Enter through all prompts)

```powershell
ssh-keygen
```

This example generates `id_ed25519` and `id_ed25519.pub`.

### 2. Copy the public key to Linux

```powershell
type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh -p <YOUR PORT NUMBER> mcpdev@<YOUR LINUX IP> "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"
```

You'll be prompted for the password once during this step.

### 3. Test passwordless SSH from Windows to Linux

```powershell
ssh -p <YOUR PORT NUMBER> mcpdev@<YOUR LINUX IP>
```

### 4. Test whether the MCP Server can be started from Windows

```powershell
ssh -p <YOUR PORT NUMBER> mcpdev@<YOUR LINUX IP> env "jdbc.url=jdbc:dbmaker:type4://<YOUR DBMAKER SERVER IP>:<YOUR DBMAKER PORT NUMBER>/MYDB" "jdbc.user=SYSADM" "jdbc.password=" java -cp "/home/mcpdev/mcp-jdbc-server/MCPServer-1.0.0-runner.jar:/path/to/dbmaker/bundle/dmjdbct4.jar" io.quarkus.runner.GeneratedMain
```

A successful connection shows the Quarkus banner and startup log, confirming the connection worked.

---

## 5. Claude Desktop MCP Configuration

Open Settings in Claude Desktop, select **Developer** in the left sidebar, and click **Edit Config** to open `claude_desktop_config.json` (this file will be empty if not yet configured).

Add the following (**paths must be adjusted per device, and must be absolute paths**):

```json
{
  "mcpServers": {
    "dbmaker-jdbc": {
      "command": "C:\\Users\\<username>\\AppData\\Local\\GitHubDesktop\\app-<version>\\resources\\app\\git\\usr\\bin\\ssh.exe",
      "args": [
        "-p", "<YOUR PORT NUMBER>",
        "mcpdev@<YOUR LINUX IP>",
        "env",
        "jdbc.url=jdbc:dbmaker:type4://<YOUR DBMAKER SERVER IP>:<YOUR DBMAKER PORT NUMBER>/MYDB",
        "jdbc.user=SYSADM",
        "jdbc.password=",
        "java",
        "-cp", "/home/mcpdev/mcp-jdbc-server/MCPServer-1.0.0-runner.jar:/path/to/dbmaker/bundle/dmjdbct4.jar",
        "io.quarkus.runner.GeneratedMain"
      ]
    }
  }
}
```

After saving this config, fully restart Claude Desktop. If there are no errors on restart, the config change was successful. If unsuccessful, a warning dialog will appear on launch and the config will roll back to its previous state.

If the change was successful and the config is correct, you should see a `dbmaker-jdbc running` entry under Settings → Developer.

If Linux or dmserver is shut down or restarted, it's best to fully quit and restart Claude Desktop as well to keep the connection alive — then you can query the database directly through the AI. JDBC and ODBC can coexist without interfering with each other.

⚠️ **This JDBC tool has no built-in read-only protection.** Any INSERT/UPDATE/DELETE will be executed directly against the database and will not be blocked by the system. Currently the only safeguard is the AI assistant actively confirming with the user whether to use ODBC or JDBC before executing a write — this is a conversational safeguard, not a system-level one.

### ⚠️ Notice: Windows built-in ssh.exe compatibility issue

Unlike Cursor, Claude Desktop cannot use Windows' built-in ssh — the connection disconnects immediately after receiving the first MCP message (`initialize`), resulting in `Server disconnected`. Replacing it with the **ssh.exe bundled with GitHub Desktop** instead of the Windows system's built-in ssh.exe resolves this issue.

**The root cause is not yet confirmed.** It's suspected to be related to differences in how the two handle stdio pipes when spawning child processes, but this has not been verified further with `ssh -vvv`, so it should not be treated as a confirmed root cause. This behavior may change with future updates to Windows OpenSSH or Claude Desktop.

Common paths:
```
C:\Program Files\Git\usr\bin\ssh.exe
```
or (if installed via GitHub Desktop):
```
C:\Users\<username>\AppData\Local\GitHubDesktop\app-<version>\resources\app\git\usr\bin\ssh.exe
```

> ⚠️ This path depends on the installed GitHub Desktop version. If the app auto-updates, the folder name may change and break this config. Installing Git for Windows standalone is recommended for a more stable path.

You can search File Explorer for available `ssh.exe` files on your device.
