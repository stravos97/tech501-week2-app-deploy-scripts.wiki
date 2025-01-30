
## Creating and Using VM Images

Creating VM images allows you to replicate your configured VMs quickly, ensuring consistency across deployments.

1. **Capture VM Image:**
    
    - **Steps:**
        - Navigate to the **first app VM** in the Azure Portal.
        - Click on **"Capture"** from the top menu.
        - **Options:**
            - **Image Name:** `tech501-haashim-app-image`
            - **Resource Group:** Choose an existing group or create a new one.
            - **Select:** "No, capture only a managed image" (uncheck the gallery option).
            - **Generalize:** Ensure the VM is generalized (deprovisioned) by running `sudo waagent -deprovision+user` before capturing.
    - **Explanation:** Capturing an image creates a template of the VM's OS and installed software, which can be used to deploy new VMs with the same configuration.
2. **Create New VM from Image:**
    
    - **Steps:**
        - Go to the **Images** section in the Azure Portal.
        - Select the **captured image** `tech501-haashim-app-image`.
        - Click **"Create VM"**.
    - **Configuration Details:**
        - **Virtual Machine Name:** `tech501-haashim-new-app-vm`
        - **Region:** Same as the image.
        - **Size:** Standard B1s
        - **Authentication Type:** SSH public key
        - **SSH Key:** Use existing SSH key.
        - **Networking:** Assign to the appropriate subnet and NSG.
    - **Explanation:** Deploying from an image ensures that the new VM has the same setup as the original, including installed software and configurations.
3. **Benefits of Using VM Images:**
    
    - **Consistency:** Ensures all VMs have identical configurations.
    - **Speed:** Rapid deployment without manual setup.
    - **Scalability:** Easily scale out by deploying multiple VMs from the same image.
