# ⚙️ Fastfetch + PowerShell Setup Guide (Windows)

1. **Open Terminal Settings**
   - Open your Windows Terminal.
   - Scroll to the bottom and click on **"Open JSON file"** — this will open `settings.json`.
   - Copy all the code from my provided settings and paste it into your own `settings.json`.

2. **Locate PowerShell Profile**
   - In the terminal, type:
     ```
     $profile
     ```
   - You’ll see something like this:
     ```
     PS C:\Users\yoges> $profile
     C:\Users\%username%\Documents\WindowsPowerShell\Microsoft.PowerShell_profile.ps1
     ```
   - Replace `%username%` with your actual Windows username.

3. **Create the PowerShell Profile File (if empty)**
   - If the folder or file doesn’t exist, go back to the terminal and run:
     ```
     New-Item -Path $profile.CurrentUserAllHosts -Type File -Force
     ```

4. **Install Fastfetch**
   - You can install Fastfetch either by downloading the `.exe` file manually, or simply typing:
     ```
     winget install fastfetch
     ```

5. **Download Fastfetch Config Files**
   - Go to the **Fastfetch** folder in the GitHub repo and download both:
     - `config`
     - `ascii`

6. **Create Configuration Directory**
   - Navigate to:
     ```
     C:\Users\%username%\
     ```
   - Create a new folder named `.config` (make it **hidden**).
   - Inside `.config`, create another folder named `fastfetch`.
   - Paste the downloaded `config` and `ascii` files into this folder.

7. **Edit Config File**
   - Open the `config` file using any text editor.
   - Replace every instance of `yoges` with your own username.
   - Save and close the file.

8. **Configure PowerShell Profile**
   - Go back to the GitHub repo and open the folder named **Powershell**.
   - Copy the code from that file.
   - Paste it into this location:
     ```
     C:\Users\yoges\Documents\WindowsPowerShell\Microsoft.PowerShell_profile.ps1
     ```
   - Again, replace `yoges` with your username.
   - Save and close.

9. **Reference Video**
   - For more clarity, you can watch this video (all credits to the creator):  
     🔗 https://youtu.be/z3NpVq-y6jU?t=241


---
---

# 🧩 GLAZE VM my shortcuts

```yaml

# ============================
#  Window State Controls
# ============================

- commands: ['toggle-floating --centered']
  bindings: ['alt+shift+space']     # Make focused window floating (centered)

- commands: ['toggle-tiling']
  bindings: ['alt+t']               # Make focused window tiling

- commands: ['toggle-fullscreen']
  bindings: ['alt+f']               # Toggle fullscreen mode

- commands: ['toggle-minimized']
  bindings: ['alt+m']               # Minimize focused window

- commands: ['close']
  bindings: ['alt+q']               # Close focused window


# ============================
#  Launchers & System
# ============================

- commands: ['shell-exec wt']
  bindings: ['alt+enter']           # Launch Terminal (Windows Terminal)

- commands: ['move-workspace --direction left']
  bindings: ['alt+shift+a']         # Move workspace to the left

- commands: ['move --workspace 1', 'focus --workspace 1']
  bindings: ['alt+shift+1']         # Move & focus workspace 1

- wm-toggle-pause: ['alt+shift+p']  # Pause WM temporarily


# ============================
#  Window Manager Controls
# ============================

- commands: ['wm-reload-config']
  bindings: ['alt+shift+r']         # Reload config file

- commands: ['wm-exit']
  bindings: ['alt+shift+e']         # Exit window manager


# ============================
#  Focus Movement
# ============================

- commands: ['focus --direction left']
  bindings: ['alt+left']

- commands: ['focus --direction right']
  bindings: ['alt+right']

- commands: ['focus --direction up']
  bindings: ['alt+up']

- commands: ['focus --direction down']
  bindings: ['alt+down']


# ============================
#  Move Windows
# ============================

- commands: ['move --direction left']
  bindings: ['alt+shift+left']

- commands: ['move --direction right']
  bindings: ['alt+shift+right']

- commands: ['move --direction up']
  bindings: ['alt+shift+up']

- commands: ['move --direction down']
  bindings: ['alt+shift+down']


# ============================
#  Resize Windows
# ============================

- commands: ['resize --width -2%']
  bindings: ['alt+u']

- commands: ['resize --width +2%']
  bindings: ['alt+p']

- commands: ['resize --height +2%']
  bindings: ['alt+o']

- commands: ['resize --height -2%']
  bindings: ['alt+i']


```