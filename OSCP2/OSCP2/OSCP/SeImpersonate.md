### 🛠️ **Windows PrivEsc via SeImpersonatePrivilege**

| Exploit / Tool                                   | Works On (OS)                      | Requirements / Notes                                                      | Technique                       |
| ------------------------------------------------ | ---------------------------------- | ------------------------------------------------------------------------- | ------------------------------- |
| **PrintSpoofer**                                 | Win10 ≤ 21H1, Server 2019, older   | SeImpersonate + Print Spooler running                                     | Named pipe impersonation        |
| **Juicy Potato**                                 | Windows ≤ 8.1 / Server 2012 R2     | SeImpersonate + CLSID abuse, needs SYSTEM CLSID                           | COM / RPC abuse                 |
| **Rogue Potato**                                 | Win10/Server 2016+ (Juicy patched) | SeImpersonate + NTLM reflection + outbound RPC trigger                    | Local NTLM reflection           |
| **RoguePotatoNG**                                | Win10 21H2+, Server 2022           | Improved variant for hardened endpoints                                   | Outbound token capture          |
| **Potato Suite (GenericPotato, PrintSpooferNG)** | Mixed                              | Flexible PoC variants by @decoder_it, handle different token types & APIs | Named pipe + COM + API switches |
| **SeImpersonateExec (C#)**                       | All w/ SeImpersonate               | Clean C# PoC using token duplication                                      | Token duplication (API-level)   |
| **PipeSystem**                                   | Win10/11/Server w/ .NET            | SeImpersonate + SYSTEM service hosting named pipe                         | Named pipe impersonation        |
| **EfsPotato**                                    | Win10 1809 - 21H2                  | EFSRPC abuse (SeImpersonate + open EFS endpoint)                          | EFSRPC named pipe               |
| **ShadowCoerce (CoercePotato)**                  | Win10/11/Server 2019/2022          | SeImpersonate + coercion + SMB server                                     | Coerce RPC to connect out       |
| **GodPotato / GodPotatoPlus**                    | Win10/11/Server (bypass UAC too)   | SeImpersonate / SeAssignPrimaryToken                                      | Multiple paths (create proc)    |

