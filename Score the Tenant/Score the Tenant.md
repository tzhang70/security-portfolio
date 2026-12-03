# Score the Tenant

## Scenario
A malicious file was discovered in one of the storage accounts overnight. I need to analyze what got protected and what was glossed over. I also need to verify why posture management did not notify the security analysts about this storage account.

## Environment
Live multi-user Azure training tenant, Reader access

## Investigation
1. To get started, I investigated all the storage accounts and found that one of them did not have Microsoft Defender for Cloud enabled. 
<img width="914" height="646" alt="image" src="https://github.com/user-attachments/assets/f0e31998-cec4-44eb-824d-c7898fa88913" />

2. I headed over to Microsoft Defender for Cloud's security alerts and found an alert named "Malicious blob uploaded to storage account". Defender for Cloud lets me know that a file with the malware type "Virus:DOS/EICAR_Test_File" was uploaded and that it is used in Lateral Movement attacks. 
<img width="333" height="694" alt="image" src="https://github.com/user-attachments/assets/f0cc9407-4d6c-4f69-a2dd-98e5f5f073d1" /> 
<img width="590" height="548" alt="image" src="https://github.com/user-attachments/assets/40fda33f-8766-4e15-adf3-e79cab1a781a" />


3. I went to the recommendations tab in Microsoft Defender for Cloud and found that Defender for Cloud had already given a warning that this misconfiguration could cause issues leaving the storage exposed to the public. The Risk Level was set to "Not Evaluated" so someone must have someone at MadHatLabs probably clicked the button "risk accepted" or "mitigated elsewhere".
<img width="407" height="669" alt="image" src="https://github.com/user-attachments/assets/2eb7fc9b-e38d-4c4c-be40-eec96ff69c8b" />

4. To confirm my suspicions, I went into the Exemptions tab and found that someone had indeed created an exemption for that specific storage account. It was Carl that "secured" it on his own volition. 
<img width="567" height="509" alt="image" src="https://github.com/user-attachments/assets/ebb0e2f9-b7ef-4756-a0ef-d823a9e18238" />

5. For my last step, I went over to Microsoft Defender to learn more about this incident. I can confirm that this issue was caught by Microsoft Defender for Cloud, but no one did anything about it and the other incidents in the queue confirm there was lateral movement and downloads of the malicious blob.

## What broke / what surprised me
1. It is just surprising how many types of incidents occur due to human negligence.

## Findings and recommendations
1. Educate people that if they are going to mitigate/excuse a risk, they should know what they are doing.
2. Audit the exemptions once in a while to see if they are still causing issues.

## What I learned
1. If I was a security analyst, I would perform weekly audits on these exemptions to prevent these types of issues.
