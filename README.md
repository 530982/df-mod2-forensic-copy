# DFIR Module 2: Forensic Copy Project

## 📌 Project Overview
In this project, I demonstrated how to create and verify a forensic copy of digital evidence using PowerShell and SHA256 hashing.

The goal was to ensure the integrity of the evidence by confirming that the copied files are identical to the original files and to show that any modification can be detected using hash values.

---

## ⚙️ Tools Used
- PowerShell (pwsh)
- Visual Studio Code (VS Code)
- Git & GitHub

---

## 🧪 Process

### 1. Created Evidence Files
I created a folder named evidence and added 5 files with sample content.

---
### 2. Copy Evidence Files
I created a copy of the evidence files
```powershell
Copy-Item ./evidence ./evidence-copy -Recurse
```
### 3. Generated Hashes for Original Evidence
I used the following command to calculate SHA256 hashes:
```powershell
Get-FileHash ./evidence/* -Algorithm SHA256 | Out-File ./evidence-hashes/evidence_hashes.txt
```
### 4. Generated Hashes for Evidence Copy
I used the following command to calculate SHA256 hashes for the Copy before/after modification:
```powershell
Get-FileHash ./evidence-copy/* -Algorithm SHA256 | Out-File ./evidence-copy-hashes/copy_hashes.txt
```
### 5. Hash Outputs
Original
Algorithm       Hash
---------       ----                                                                 
Evidence1
SHA256          0853719A1CE6AB385E626090F225C87915C1D3ACA2C2DDF413C027C26520DA40     
Evidence2
SHA256          73364F8A557F17E39A7FE71122763C9C7CDA15D1F247B75F2631B1FE6B3E095A     
Evidence3
SHA256          3A0B7744B0FE4F77B23C62C00A2BCE250FD2B6988676CB7743CB7CC927F21B8B     
Evidence4
SHA256          93F7E397C7DC436D0975348CDE6F0B12A8D8FA4BB8C88860108F667A36347E0B     
Evidence5
SHA256          CAA478DB6BDF0A6015EB7EFC709B86D134799848C1BDB5CA3BFC2202658A5BA9     
Copy
Algorithm       Hash
---------       ----                                                                 
Evidence1
SHA256          0853719A1CE6AB385E626090F225C87915C1D3ACA2C2DDF413C027C26520DA40     
Evidence2
SHA256          73364F8A557F17E39A7FE71122763C9C7CDA15D1F247B75F2631B1FE6B3E095A     
Evidence3
SHA256          3A0B7744B0FE4F77B23C62C00A2BCE250FD2B6988676CB7743CB7CC927F21B8B     
Evidence4
SHA256          93F7E397C7DC436D0975348CDE6F0B12A8D8FA4BB8C88860108F667A36347E0B     
Evidence5
SHA256          CAA478DB6BDF0A6015EB7EFC709B86D134799848C1BDB5CA3BFC2202658A5BA9
Copy (modified)
Algorithm       Hash                                                                   
---------       ----                                                                   
Evidence1
SHA256          9004ADC3F5360912111A71C3C7F66785F74DDF88A937C69A5DFC5E5224EF3E79       
Evidence2
SHA256          73364F8A557F17E39A7FE71122763C9C7CDA15D1F247B75F2631B1FE6B3E095A       
Evidence3
SHA256          3A0B7744B0FE4F77B23C62C00A2BCE250FD2B6988676CB7743CB7CC927F21B8B       
Evidence4
SHA256          93F7E397C7DC436D0975348CDE6F0B12A8D8FA4BB8C88860108F667A36347E0B       
Evidence5
SHA256          CAA478DB6BDF0A6015EB7EFC709B86D134799848C1BDB5CA3BFC2202658A5BA9

All hash results were stored outside of the evidence folders to preserve forensic integrity and prevent accidental modification of original data.
### 6. Verification Results

- All original and copied file hashes matched before modification.
- After modifying one file in the evidence-copy folder, its hash value changed.
- The remaining files retained matching hashes.

This confirms that hashing successfully detects even minor changes to evidence.
## Conclusion

This project demonstrated how forensic investigators can safely duplicate evidence while preserving its integrity. By using SHA256 hashing, it is possible to verify that copies are exact matches and detect any unauthorized changes.

This process is essential in digital forensics to ensure evidence remains reliable and admissible.