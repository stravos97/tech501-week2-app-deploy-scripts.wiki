## Best Practices for Deleting VMs

Properly deleting VMs ensures that no unnecessary resources are left running, which can incur unwanted costs and security risks.

### Deletion Steps

1. **Identify Associated Resources:**
    
    - Determine all resources linked to the VM, including:
        - **Virtual Machine**
        - **Public and Private IP Addresses**
        - **Network Security Groups (NSGs)**
        - **Network Interfaces**
        - **Disks (OS and Data)**
    - **Tip:** Use consistent naming conventions (e.g., `week1-vm`) to easily identify related resources.
2. **Do Not Delete Resource Groups:**
    
    - **Explanation:** Resource groups may contain other critical resources. Only delete the specific resources associated with the VM to avoid unintended disruptions.
3. **Force Delete the VM:**
    
    - **Steps:**
        - Navigate to the **Virtual Machine** in the Azure Portal.
        - Click on the **three-dot menu** (ellipsis) next to the VM name.
        - Select **"Delete"**.
        - Choose **"Force Delete"** to remove all associated resources.
        - Confirm the deletion by typing the VM name when prompted.
    - **Explanation:** Force deleting ensures that all linked resources (IP, NSG, NIC, disks) are removed alongside the VM.
4. **Verify Deletion:**
    
    - Check the **Resource Groups** and **All Resources** sections to ensure that no remnants of the VM remain.

### Additional Tips

- **Monitor Resource Usage:** Regularly review your Azure resources to identify and remove unused or unnecessary assets.
- **Security:** Ensure that deleting VMs does not leave sensitive data exposed. Always backup important data before deletion.
