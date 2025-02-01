
## 3. Creating and Using VM Images

Using VM images allows you to quickly replicate a configured VM, ensuring consistency across deployments.

### **Capture a VM Image**

1. **Navigate to the App VM:**  
    In the Azure Portal, select your first application VM.
2. **Capture the Image:**
    - Click **"Capture"** in the top menu.
    - **Image Name:** `tech501-haashim-app-image`
    - **Resource Group:** Choose an existing group or create a new one.
    - **Capture Type:** Select **"No, capture only a managed image"** (uncheck gallery options).
    - **Generalize the VM:** Run `sudo waagent -deprovision+user` to prepare the VM for imaging.

### **Create a New VM from the Captured Image**

1. **Go to the Images Section:**  
    In the Azure Portal, navigate to **Images**.
2. **Select Your Image:**  
    Choose `tech501-haashim-app-image` and click **"Create VM"**.
3. **Configure the New VM:**
    - **Name:** `tech501-haashim-new-app-vm`
    - **Region:** Use the same region as the image.
    - **Size:** Standard B1s.
    - **Authentication:** SSH public key (reuse your existing SSH key).
    - **Networking:** Assign the VM to the appropriate subnet and NSG.
4. **Outcome:**  
    The new VM inherits the same OS configuration and installed software as the original.

### **Benefits of Using VM Images**

- **Consistency:** All VMs have identical configurations.
- **Speed:** Rapid deployment without repetitive manual setup.
- **Scalability:** Easily scale out by deploying multiple VMs from the same image.