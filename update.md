
---

## **Step 1: Make changes**

* Update any files in your extension, e.g.:

  * `pencil-icon.png` → new icon
  * `pencil-icon-theme.json` → add/remove file extensions
  * `package.json` → increment the version

**Important:** Increment the version in `package.json`:

```json
"version": "0.0.2"  // bump this every time you update
```

> VS Code uses the version number to determine if it’s an update.

---

## **Step 2: Repackage the extension**

From your extension folder:

```bash
cd ~/prog/pencil-icon-theme
vsce package
```

* This creates a new `.vsix`, e.g., `pencil-icon-theme-0.0.2.vsix`.

---

## **Step 3: Install the updated VSIX**

You have two options:

### **Option A: GUI method**

1. Open VS Code (WSL or normal)
2. Press `Ctrl+Shift+P` → **Install from VSIX…**
3. Select the new `.vsix` file
4. VS Code will **replace the old version automatically**.

### **Option B: Terminal method**

```bash
code --install-extension pencil-icon-theme-0.0.2.vsix --force
```

> The `--force` flag ensures VS Code replaces the old version.

---

## **Step 4: Reload VS Code**

* After installation, reload the window: `Ctrl+Shift+P` → **Reload Window**.
* Your `.pcl` files will now use the updated icon or settings.

---

### ✅ **Tip for frequent updates**

1. Always bump the version in `package.json`.
2. Keep the `.vsix` files versioned for reference.
3. If you want to distribute publicly later, you can publish updates to the **VS Code Marketplace**, which handles versioning automatically.

---

