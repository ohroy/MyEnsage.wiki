```
00007FFEAF4CEC70                                         | 48 89 5C 24 08                | mov qword ptr ss:[rsp+8],rbx            | calllllll头部
00007FFEAF4CEC75                                         | 48 89 6C 24 10                | mov qword ptr ss:[rsp+10],rbp           |
00007FFEAF4CEC7A                                         | 48 89 74 24 18                | mov qword ptr ss:[rsp+18],rsi           |
00007FFEAF4CEC7F                                         | 48 89 7C 24 20                | mov qword ptr ss:[rsp+20],rdi           |
00007FFEAF4CEC84                                         | 41 56                         | push r14                                |
00007FFEAF4CEC86                                         | 48 83 EC 20                   | sub rsp,20                              |
00007FFEAF4CEC8A                                         | 8B 05 F8 F8 40 00             | mov eax,dword ptr ds:[7FFEAF8DE588]     | 这里面存的可能就是游戏模式
00007FFEAF4CEC90                                         | 41 0F B6 F9                   | movzx edi,r9b                           |
00007FFEAF4CEC94                                         | 41 8B F0                      | mov esi,r8d                             |
00007FFEAF4CEC97                                         | 8B EA                         | mov ebp,edx                             |
00007FFEAF4CEC99                                         | 4C 8B F1                      | mov r14,rcx                             |
00007FFEAF4CEC9C                                         | A8 01                         | test al,1                               |
00007FFEAF4CEC9E                                         | 75 2E                         | jne fermxj.7FFEAF4CECCE                 |
00007FFEAF4CECA0                                         | 83 C8 01                      | or eax,1                                |
00007FFEAF4CECA3                                         | 48 8D 0D E6 F8 40 00          | lea rcx,qword ptr ds:[7FFEAF8DE590]     |
00007FFEAF4CECAA                                         | 33 D2                         | xor edx,edx                             |
00007FFEAF4CECAC                                         | 41 B8 80 00 00 00             | mov r8d,80                              |
00007FFEAF4CECB2                                         | 89 05 D0 F8 40 00             | mov dword ptr ds:[7FFEAF8DE588],eax     |
00007FFEAF4CECB8                                         | E8 13 C3 1C 00                | call fermxj.7FFEAF69AFD0                |
00007FFEAF4CECBD                                         | E8 7E 43 00 00                | call fermxj.7FFEAF4D3040                |
00007FFEAF4CECC2                                         | 48 8D 0D 57 50 23 00          | lea rcx,qword ptr ds:[7FFEAF703D20]     |
00007FFEAF4CECC9                                         | E8 2E 65 1C 00                | call fermxj.7FFEAF6951FC                |
00007FFEAF4CECCE                                         | 48 8D 0D BB F8 40 00          | lea rcx,qword ptr ds:[7FFEAF8DE590]     |
00007FFEAF4CECD5                                         | E8 1D 62 80 00                | call fermxj.7FFEAFCD4EF7                |
00007FFEAF4CECDA                                         | 90                            | nop                                     |
00007FFEAF4CECDB                                         | 84 C0                         | test al,al                              |
00007FFEAF4CECDD                                         | 0F 84 94 00 00 00             | je fermxj.7FFEAF4CED77                  |
00007FFEAF4CECE3                                         | 48 8D 0D 8E E6 2A 00          | lea rcx,qword ptr ds:[7FFEAF77D378]     | 7FFEAF77D378:"Game::PreIngameUpdate"
00007FFEAF4CECEA                                         | E8 51 22 FE FF                | call <fermxj.Ensage.1032>               |
00007FFEAF4CECEF                                         | E8 0C 59 01 00                | call <fermxj.Ensage.498>                |
00007FFEAF4CECF4                                         | 48 8D 48 60                   | lea rcx,qword ptr ds:[rax+60]           |
00007FFEAF4CECF8                                         | E8 D3 DF 00 00                | call fermxj.7FFEAF4DCCD0                |
00007FFEAF4CECFD                                         | 48 8D 0D 74 E6 2A 00          | lea rcx,qword ptr ds:[7FFEAF77D378]     | 7FFEAF77D378:"Game::PreIngameUpdate"
00007FFEAF4CED04                                         | E8 67 25 FE FF                | call <fermxj.Ensage.1035>               |
00007FFEAF4CED09                                         | 48 8D 0D 80 E6 2A 00          | lea rcx,qword ptr ds:[7FFEAF77D390]     | 7FFEAF77D390:"Game::IngameUpdate"
00007FFEAF4CED10                                         | E8 2B 22 FE FF                | call <fermxj.Ensage.1032>               |
00007FFEAF4CED15                                         | E8 E6 58 01 00                | call <fermxj.Ensage.498>                |
00007FFEAF4CED1A                                         | 48 8D 88 80 00 00 00          | lea rcx,qword ptr ds:[rax+80]           |
00007FFEAF4CED21                                         | E8 AA DF 00 00                | call fermxj.7FFEAF4DCCD0                |
00007FFEAF4CED26                                         | 48 8D 0D 63 E6 2A 00          | lea rcx,qword ptr ds:[7FFEAF77D390]     | 7FFEAF77D390:"Game::IngameUpdate"
00007FFEAF4CED2D                                         | E8 3E 25 FE FF                | call <fermxj.Ensage.1035>               |
00007FFEAF4CED32                                         | 8B 05 50 F8 40 00             | mov eax,dword ptr ds:[7FFEAF8DE588]     |
00007FFEAF4CED38                                         | A8 01                         | test al,1                               |
00007FFEAF4CED3A                                         | 75 2E                         | jne fermxj.7FFEAF4CED6A                 |
00007FFEAF4CED3C                                         | 83 C8 01                      | or eax,1                                |
00007FFEAF4CED3F                                         | 48 8D 0D 4A F8 40 00          | lea rcx,qword ptr ds:[7FFEAF8DE590]     |
00007FFEAF4CED46                                         | 33 D2                         | xor edx,edx                             |
00007FFEAF4CED48                                         | 41 B8 80 00 00 00             | mov r8d,80                              |
00007FFEAF4CED4E                                         | 89 05 34 F8 40 00             | mov dword ptr ds:[7FFEAF8DE588],eax     |
00007FFEAF4CED54                                         | E8 77 C2 1C 00                | call fermxj.7FFEAF69AFD0                |
00007FFEAF4CED59                                         | E8 E2 42 00 00                | call fermxj.7FFEAF4D3040                |
00007FFEAF4CED5E                                         | 48 8D 0D BB 4F 23 00          | lea rcx,qword ptr ds:[7FFEAF703D20]     |
00007FFEAF4CED65                                         | E8 92 64 1C 00                | call fermxj.7FFEAF6951FC                |
00007FFEAF4CED6A                                         | 48 8D 0D 1F F8 40 00          | lea rcx,qword ptr ds:[7FFEAF8DE590]     |
00007FFEAF4CED71                                         | E8 24 55 80 00                | call fermxj.7FFEAFCD429A                |
00007FFEAF4CED76                                         | 90                            | nop                                     |
00007FFEAF4CED77                                         | 48 8B 05 72 AC 40 00          | mov rax,qword ptr ds:[<Ensage.1551>]    |
00007FFEAF4CED7E                                         | 48 8B 18                      | mov rbx,qword ptr ds:[rax]              |
00007FFEAF4CED81                                         | 48 85 DB                      | test rbx,rbx                            |
00007FFEAF4CED84                                         | 74 48                         | je fermxj.7FFEAF4CEDCE                  |
00007FFEAF4CED86                                         | 48 8B CB                      | mov rcx,rbx                             |
00007FFEAF4CED89                                         | E8 C2 F8 FE FF                | call <fermxj.Ensage.754>                |
00007FFEAF4CED8E                                         | 8B 08                         | mov ecx,dword ptr ds:[rax]              |
00007FFEAF4CED90                                         | 8D 41 FE                      | lea eax,dword ptr ds:[rcx-2]            |
00007FFEAF4CED93                                         | 83 F8 04                      | cmp eax,4                               |
00007FFEAF4CED96                                         | 76 05                         | jbe fermxj.7FFEAF4CED9D                 |
00007FFEAF4CED98                                         | 83 F9 08                      | cmp ecx,8                               |
00007FFEAF4CED9B                                         | 75 31                         | jne fermxj.7FFEAF4CEDCE                 |
00007FFEAF4CED9D                                         | 48 8B CB                      | mov rcx,rbx                             |
00007FFEAF4CEDA0                                         | E8 AB 3C FF FF                | call <fermxj.Ensage.569>                |
00007FFEAF4CEDA5                                         | 48 8B 15 54 E7 40 00          | mov rdx,qword ptr ds:[7FFEAF8DD500]     |
00007FFEAF4CEDAC                                         | 48 39 10                      | cmp qword ptr ds:[rax],rdx              |
00007FFEAF4CEDAF                                         | 74 1D                         | je fermxj.7FFEAF4CEDCE                  |
00007FFEAF4CEDB1                                         | 33 C9                         | xor ecx,ecx                             |
00007FFEAF4CEDB3                                         | E8 28 76 00 00                | call fermxj.7FFEAF4D63E0                | 关键calllll
00007FFEAF4CEDB8                                         | 85 C0                         | test eax,eax                            |
00007FFEAF4CEDBA                                         | 75 12                         | jne fermxj.7FFEAF4CEDCE                 |
00007FFEAF4CEDBC                                         | 48 8B CB                      | mov rcx,rbx                             |
00007FFEAF4CEDBF                                         | E8 8C 3C FF FF                | call <fermxj.Ensage.569>                |
00007FFEAF4CEDC4                                         | 48 8B 08                      | mov rcx,qword ptr ds:[rax]              |
00007FFEAF4CEDC7                                         | 48 89 0D 32 E7 40 00          | mov qword ptr ds:[7FFEAF8DD500],rcx     |
00007FFEAF4CEDCE                                         | E8 0D 25 01 00                | call <fermxj.Ensage.1002>               |
00007FFEAF4CEDD3                                         | 44 0F B6 CF                   | movzx r9d,dil                           |
00007FFEAF4CEDD7                                         | 44 8B C6                      | mov r8d,esi                             |
00007FFEAF4CEDDA                                         | 8B D5                         | mov edx,ebp                             |
00007FFEAF4CEDDC                                         | 49 8B CE                      | mov rcx,r14                             |
00007FFEAF4CEDDF                                         | 48 8B 5C 24 30                | mov rbx,qword ptr ss:[rsp+30]           |
00007FFEAF4CEDE4                                         | 48 8B 6C 24 38                | mov rbp,qword ptr ss:[rsp+38]           |
00007FFEAF4CEDE9                                         | 48 8B 74 24 40                | mov rsi,qword ptr ss:[rsp+40]           |
00007FFEAF4CEDEE                                         | 48 8B 7C 24 48                | mov rdi,qword ptr ss:[rsp+48]           |
00007FFEAF4CEDF3                                         | 48 83 C4 20                   | add rsp,20                              |
00007FFEAF4CEDF7                                         | 41 5E                         | pop r14                                 |
00007FFEAF4CEDF9                                         | 48 FF 25 20 AB 40 00          | jmp qword ptr ds:[7FFEAF8D9920]         |
00007FFEAF4CEE00                                         | 48 83 EC 28                   | sub rsp,28                              |
00007FFEAF4CEE04                                         | 8B 05 7E F7 40 00             | mov eax,dword ptr ds:[7FFEAF8DE588]     |
00007FFEAF4CEE0A                                         | A8 01                         | test al,1                               |
00007FFEAF4CEE0C                                         | 75 2E                         | jne fermxj.7FFEAF4CEE3C                 |
00007FFEAF4CEE0E                                         | 83 C8 01                      | or eax,1                                |
00007FFEAF4CEE11                                         | 48 8D 0D 78 F7 40 00          | lea rcx,qword ptr ds:[7FFEAF8DE590]     |
00007FFEAF4CEE18                                         | 33 D2                         | xor edx,edx                             |
00007FFEAF4CEE1A                                         | 41 B8 80 00 00 00             | mov r8d,80                              |
00007FFEAF4CEE20                                         | 89 05 62 F7 40 00             | mov dword ptr ds:[7FFEAF8DE588],eax     |
00007FFEAF4CEE26                                         | E8 A5 C1 1C 00                | call fermxj.7FFEAF69AFD0                |
00007FFEAF4CEE2B                                         | E8 10 42 00 00                | call fermxj.7FFEAF4D3040                |
00007FFEAF4CEE30                                         | 48 8D 0D E9 4E 23 00          | lea rcx,qword ptr ds:[7FFEAF703D20]     |
00007FFEAF4CEE37                                         | E8 C0 63 1C 00                | call fermxj.7FFEAF6951FC                |
00007FFEAF4CEE3C                                         | 48 8D 0D 4D F7 40 00          | lea rcx,qword ptr ds:[7FFEAF8DE590]     |
00007FFEAF4CEE43                                         | E8 AF 60 80 00                | call fermxj.7FFEAFCD4EF7                |
00007FFEAF4CEE48                                         | 90                            | nop                                     |
00007FFEAF4CEE49                                         | 84 C0                         | test al,al                              |
00007FFEAF4CEE4B                                         | 74 6B                         | je fermxj.7FFEAF4CEEB8                  |
00007FFEAF4CEE4D                                         | 48 8D 0D 54 E5 2A 00          | lea rcx,qword ptr ds:[7FFEAF77D3A8]     | 7FFEAF77D3A8:"Game::End"
00007FFEAF4CEE54                                         | E8 E7 20 FE FF                | call <fermxj.Ensage.1032>               |
00007FFEAF4CEE59                                         | E8 A2 57 01 00                | call <fermxj.Ensage.498>                |
00007FFEAF4CEE5E                                         | 48 8D 48 20                   | lea rcx,qword ptr ds:[rax+20]           |
00007FFEAF4CEE62                                         | E8 69 DE 00 00                | call fermxj.7FFEAF4DCCD0                |
00007FFEAF4CEE67                                         | 48 8D 0D 3A E5 2A 00          | lea rcx,qword ptr ds:[7FFEAF77D3A8]     | 7FFEAF77D3A8:"Game::End"
00007FFEAF4CEE6E                                         | E8 FD 23 FE FF                | call <fermxj.Ensage.1035>               |
00007FFEAF4CEE73                                         | 8B 05 0F F7 40 00             | mov eax,dword ptr ds:[7FFEAF8DE588]     |
00007FFEAF4CEE79                                         | A8 01                         | test al,1                               |
00007FFEAF4CEE7B                                         | 75 2E                         | jne fermxj.7FFEAF4CEEAB                 |
00007FFEAF4CEE7D                                         | 83 C8 01                      | or eax,1                                |
00007FFEAF4CEE80                                         | 48 8D 0D 09 F7 40 00          | lea rcx,qword ptr ds:[7FFEAF8DE590]     |
00007FFEAF4CEE87                                         | 33 D2                         | xor edx,edx                             |
00007FFEAF4CEE89                                         | 41 B8 80 00 00 00             | mov r8d,80                              |
00007FFEAF4CEE8F                                         | 89 05 F3 F6 40 00             | mov dword ptr ds:[7FFEAF8DE588],eax     |
00007FFEAF4CEE95                                         | E8 36 C1 1C 00                | call fermxj.7FFEAF69AFD0                |
00007FFEAF4CEE9A                                         | E8 A1 41 00 00                | call fermxj.7FFEAF4D3040                |
00007FFEAF4CEE9F                                         | 48 8D 0D 7A 4E 23 00          | lea rcx,qword ptr ds:[7FFEAF703D20]     |
00007FFEAF4CEEA6                                         | E8 51 63 1C 00                | call fermxj.7FFEAF6951FC                |
00007FFEAF4CEEAB                                         | 48 8D 0D DE F6 40 00          | lea rcx,qword ptr ds:[7FFEAF8DE590]     |
00007FFEAF4CEEB2                                         | E8 E3 53 80 00                | call fermxj.7FFEAFCD429A                |
00007FFEAF4CEEB7                                         | 90                            | nop                                     |
00007FFEAF4CEEB8                                         | 48 83 C4 28                   | add rsp,28                              |
00007FFEAF4CEEBC                                         | 48 FF 25 55 AA 40 00          | jmp qword ptr ds:[7FFEAF8D9918]         |




0x7ffeaf8de588-0x7ffeaf3b0000








00007FFEB00DEC70                   | 48 89 5C 24 08                | mov qword ptr ss:[rsp+8],rbx            | calllllll头部
00007FFEB00DEC75                   | 48 89 6C 24 10                | mov qword ptr ss:[rsp+10],rbp           |
00007FFEB00DEC7A                   | 48 89 74 24 18                | mov qword ptr ss:[rsp+18],rsi           |
00007FFEB00DEC7F                   | 48 89 7C 24 20                | mov qword ptr ss:[rsp+20],rdi           |
00007FFEB00DEC84                   | 41 56                         | push r14                                |
00007FFEB00DEC86                   | 48 83 EC 20                   | sub rsp,20                              |
00007FFEB00DEC8A                   | 8B 05 F8 F8 40 00             | mov eax,dword ptr ds:[7FFEB04EE588]     | 这里面存的可能就是游戏模式
00007FFEB00DEC90                   | 41 0F B6 F9                   | movzx edi,r9b                           |
00007FFEB00DEC94                   | 41 8B F0                      | mov esi,r8d                             |
00007FFEB00DEC97                   | 8B EA                         | mov ebp,edx                             |
00007FFEB00DEC99                   | 4C 8B F1                      | mov r14,rcx                             |
00007FFEB00DEC9C                   | A8 01                         | test al,1                               |
00007FFEB00DEC9E                   | 75 2E                         | jne fermxj.7FFEB00DECCE                 |
00007FFEB00DECA0                   | 83 C8 01                      | or eax,1                                |
00007FFEB00DECA3                   | 48 8D 0D E6 F8 40 00          | lea rcx,qword ptr ds:[7FFEB04EE590]     |
00007FFEB00DECAA                   | 33 D2                         | xor edx,edx                             |
00007FFEB00DECAC                   | 41 B8 80 00 00 00             | mov r8d,80                              |
00007FFEB00DECB2                   | 89 05 D0 F8 40 00             | mov dword ptr ds:[7FFEB04EE588],eax     |
00007FFEB00DECB8                   | E8 13 C3 1C 00                | call fermxj.7FFEB02AAFD0                |
00007FFEB00DECBD                   | E8 7E 43 00 00                | call fermxj.7FFEB00E3040                |
00007FFEB00DECC2                   | 48 8D 0D 57 50 23 00          | lea rcx,qword ptr ds:[7FFEB0313D20]     |
00007FFEB00DECC9                   | E8 2E 65 1C 00                | call fermxj.7FFEB02A51FC                |
00007FFEB00DECCE                   | 48 8D 0D BB F8 40 00          | lea rcx,qword ptr ds:[7FFEB04EE590]     |
00007FFEB00DECD5                   | E8 1D 62 80 00                | call fermxj.7FFEB08E4EF7                |
00007FFEB00DECDA                   | 90                            | nop                                     |
00007FFEB00DECDB                   | 84 C0                         | test al,al                              |
00007FFEB00DECDD                   | 0F 84 94 00 00 00             | je fermxj.7FFEB00DED77                  |
00007FFEB00DECE3                   | 48 8D 0D 8E E6 2A 00          | lea rcx,qword ptr ds:[7FFEB038D378]     | 7FFEB038D378:"Game::PreIngameUpdate"
00007FFEB00DECEA                   | E8 51 22 FE FF                | call <fermxj.Ensage.1032>               |
00007FFEB00DECEF                   | E8 0C 59 01 00                | call <fermxj.Ensage.498>                |
00007FFEB00DECF4                   | 48 8D 48 60                   | lea rcx,qword ptr ds:[rax+60]           |
00007FFEB00DECF8                   | E8 D3 DF 00 00                | call fermxj.7FFEB00ECCD0                |
00007FFEB00DECFD                   | 48 8D 0D 74 E6 2A 00          | lea rcx,qword ptr ds:[7FFEB038D378]     | 7FFEB038D378:"Game::PreIngameUpdate"
00007FFEB00DED04                   | E8 67 25 FE FF                | call <fermxj.Ensage.1035>               |
00007FFEB00DED09                   | 48 8D 0D 80 E6 2A 00          | lea rcx,qword ptr ds:[7FFEB038D390]     | 7FFEB038D390:"Game::IngameUpdate"
00007FFEB00DED10                   | E8 2B 22 FE FF                | call <fermxj.Ensage.1032>               |
00007FFEB00DED15                   | E8 E6 58 01 00                | call <fermxj.Ensage.498>                |
00007FFEB00DED1A                   | 48 8D 88 80 00 00 00          | lea rcx,qword ptr ds:[rax+80]           |
00007FFEB00DED21                   | E8 AA DF 00 00                | call fermxj.7FFEB00ECCD0                |
00007FFEB00DED26                   | 48 8D 0D 63 E6 2A 00          | lea rcx,qword ptr ds:[7FFEB038D390]     | 7FFEB038D390:"Game::IngameUpdate"
00007FFEB00DED2D                   | E8 3E 25 FE FF                | call <fermxj.Ensage.1035>               |
00007FFEB00DED32                   | 8B 05 50 F8 40 00             | mov eax,dword ptr ds:[7FFEB04EE588]     |
00007FFEB00DED38                   | A8 01                         | test al,1                               |
00007FFEB00DED3A                   | 75 2E                         | jne fermxj.7FFEB00DED6A                 |
00007FFEB00DED3C                   | 83 C8 01                      | or eax,1                                |
00007FFEB00DED3F                   | 48 8D 0D 4A F8 40 00          | lea rcx,qword ptr ds:[7FFEB04EE590]     |
00007FFEB00DED46                   | 33 D2                         | xor edx,edx                             |
00007FFEB00DED48                   | 41 B8 80 00 00 00             | mov r8d,80                              |
00007FFEB00DED4E                   | 89 05 34 F8 40 00             | mov dword ptr ds:[7FFEB04EE588],eax     |
00007FFEB00DED54                   | E8 77 C2 1C 00                | call fermxj.7FFEB02AAFD0                |
00007FFEB00DED59                   | E8 E2 42 00 00                | call fermxj.7FFEB00E3040                |
00007FFEB00DED5E                   | 48 8D 0D BB 4F 23 00          | lea rcx,qword ptr ds:[7FFEB0313D20]     |
00007FFEB00DED65                   | E8 92 64 1C 00                | call fermxj.7FFEB02A51FC                |
00007FFEB00DED6A                   | 48 8D 0D 1F F8 40 00          | lea rcx,qword ptr ds:[7FFEB04EE590]     |
00007FFEB00DED71                   | E8 24 55 80 00                | call fermxj.7FFEB08E429A                |
00007FFEB00DED76                   | 90                            | nop                                     |
00007FFEB00DED77                   | 48 8B 05 72 AC 40 00          | mov rax,qword ptr ds:[<Ensage.1551>]    |
00007FFEB00DED7E                   | 48 8B 18                      | mov rbx,qword ptr ds:[rax]              |
00007FFEB00DED81                   | 48 85 DB                      | test rbx,rbx                            |
00007FFEB00DED84                   | 74 48                         | je fermxj.7FFEB00DEDCE                  | path to jump
00007FFEB00DED86                   | 48 8B CB                      | mov rcx,rbx                             |
00007FFEB00DED89                   | E8 C2 F8 FE FF                | call <fermxj.Ensage.754>                | 获取游戏类型
00007FFEB00DED8E                   | 8B 08                         | mov ecx,dword ptr ds:[rax]              |
00007FFEB00DED90                   | 8D 41 FE                      | lea eax,dword ptr ds:[rcx-2]            |
00007FFEB00DED93                   | 83 F8 04                      | cmp eax,4                               |
00007FFEB00DED96                   | 76 05                         | jbe fermxj.7FFEB00DED9D                 |
00007FFEB00DED98                   | 83 F9 08                      | cmp ecx,8                               |
00007FFEB00DED9B                   | 75 31                         | jne fermxj.7FFEB00DEDCE                 |
00007FFEB00DED9D                   | 48 8B CB                      | mov rcx,rbx                             |
00007FFEB00DEDA0                   | E8 AB 3C FF FF                | call <fermxj.Ensage.569>                |
00007FFEB00DEDA5                   | 48 8B 15 54 E7 40 00          | mov rdx,qword ptr ds:[7FFEB04ED500]     |
00007FFEB00DEDAC                   | 48 39 10                      | cmp qword ptr ds:[rax],rdx              |
00007FFEB00DEDAF                   | 74 1D                         | je fermxj.7FFEB00DEDCE                  |
00007FFEB00DEDB1                   | 33 C9                         | xor ecx,ecx                             |
00007FFEB00DEDB3                   | E8 28 76 00 00                | call fermxj.7FFEB00E63E0                | 关键calllll
00007FFEB00DEDB8                   | 85 C0                         | test eax,eax                            |
00007FFEB00DEDBA                   | 75 12                         | jne fermxj.7FFEB00DEDCE                 |
00007FFEB00DEDBC                   | 48 8B CB                      | mov rcx,rbx                             |
00007FFEB00DEDBF                   | E8 8C 3C FF FF                | call <fermxj.Ensage.569>                |
00007FFEB00DEDC4                   | 48 8B 08                      | mov rcx,qword ptr ds:[rax]              |
00007FFEB00DEDC7                   | 48 89 0D 32 E7 40 00          | mov qword ptr ds:[7FFEB04ED500],rcx     |
00007FFEB00DEDCE                   | E8 0D 25 01 00                | call <fermxj.Ensage.1002>               |
00007FFEB00DEDD3                   | 44 0F B6 CF                   | movzx r9d,dil                           |
00007FFEB00DEDD7                   | 44 8B C6                      | mov r8d,esi                             |
00007FFEB00DEDDA                   | 8B D5                         | mov edx,ebp                             |
00007FFEB00DEDDC                   | 49 8B CE                      | mov rcx,r14                             |
00007FFEB00DEDDF                   | 48 8B 5C 24 30                | mov rbx,qword ptr ss:[rsp+30]           |
00007FFEB00DEDE4                   | 48 8B 6C 24 38                | mov rbp,qword ptr ss:[rsp+38]           |
00007FFEB00DEDE9                   | 48 8B 74 24 40                | mov rsi,qword ptr ss:[rsp+40]           |
00007FFEB00DEDEE                   | 48 8B 7C 24 48                | mov rdi,qword ptr ss:[rsp+48]           |
00007FFEB00DEDF3                   | 48 83 C4 20                   | add rsp,20                              |
00007FFEB00DEDF7                   | 41 5E                         | pop r14                                 |
00007FFEB00DEDF9                   | 48 FF 25 20 AB 40 00          | jmp qword ptr ds:[7FFEB04E9920]         |
00007FFEB00DEE00                   | 48 83 EC 28                   | sub rsp,28                              |
00007FFEB00DEE04                   | 8B 05 7E F7 40 00             | mov eax,dword ptr ds:[7FFEB04EE588]     |
00007FFEB00DEE0A                   | A8 01                         | test al,1                               |
00007FFEB00DEE0C                   | 75 2E                         | jne fermxj.7FFEB00DEE3C                 |
00007FFEB00DEE0E                   | 83 C8 01                      | or eax,1                                |
00007FFEB00DEE11                   | 48 8D 0D 78 F7 40 00          | lea rcx,qword ptr ds:[7FFEB04EE590]     |
00007FFEB00DEE18                   | 33 D2                         | xor edx,edx                             |
00007FFEB00DEE1A                   | 41 B8 80 00 00 00             | mov r8d,80                              |
00007FFEB00DEE20                   | 89 05 62 F7 40 00             | mov dword ptr ds:[7FFEB04EE588],eax     |
00007FFEB00DEE26                   | E8 A5 C1 1C 00                | call fermxj.7FFEB02AAFD0                |
00007FFEB00DEE2B                   | E8 10 42 00 00                | call fermxj.7FFEB00E3040                |
00007FFEB00DEE30                   | 48 8D 0D E9 4E 23 00          | lea rcx,qword ptr ds:[7FFEB0313D20]     |
00007FFEB00DEE37                   | E8 C0 63 1C 00                | call fermxj.7FFEB02A51FC                |
00007FFEB00DEE3C                   | 48 8D 0D 4D F7 40 00          | lea rcx,qword ptr ds:[7FFEB04EE590]     |
00007FFEB00DEE43                   | E8 AF 60 80 00                | call fermxj.7FFEB08E4EF7                |
00007FFEB00DEE48                   | 90                            | nop                                     |
00007FFEB00DEE49                   | 84 C0                         | test al,al                              |
00007FFEB00DEE4B                   | 74 6B                         | je fermxj.7FFEB00DEEB8                  |
00007FFEB00DEE4D                   | 48 8D 0D 54 E5 2A 00          | lea rcx,qword ptr ds:[7FFEB038D3A8]     | 7FFEB038D3A8:"Game::End"
00007FFEB00DEE54                   | E8 E7 20 FE FF                | call <fermxj.Ensage.1032>               |
00007FFEB00DEE59                   | E8 A2 57 01 00                | call <fermxj.Ensage.498>                |
00007FFEB00DEE5E                   | 48 8D 48 20                   | lea rcx,qword ptr ds:[rax+20]           |
00007FFEB00DEE62                   | E8 69 DE 00 00                | call fermxj.7FFEB00ECCD0                |
00007FFEB00DEE67                   | 48 8D 0D 3A E5 2A 00          | lea rcx,qword ptr ds:[7FFEB038D3A8]     | 7FFEB038D3A8:"Game::End"
00007FFEB00DEE6E                   | E8 FD 23 FE FF                | call <fermxj.Ensage.1035>               |
00007FFEB00DEE73                   | 8B 05 0F F7 40 00             | mov eax,dword ptr ds:[7FFEB04EE588]     |
00007FFEB00DEE79                   | A8 01                         | test al,1                               |
00007FFEB00DEE7B                   | 75 2E                         | jne fermxj.7FFEB00DEEAB                 |
00007FFEB00DEE7D                   | 83 C8 01                      | or eax,1                                |
00007FFEB00DEE80                   | 48 8D 0D 09 F7 40 00          | lea rcx,qword ptr ds:[7FFEB04EE590]     |
00007FFEB00DEE87                   | 33 D2                         | xor edx,edx                             |
00007FFEB00DEE89                   | 41 B8 80 00 00 00             | mov r8d,80                              |
00007FFEB00DEE8F                   | 89 05 F3 F6 40 00             | mov dword ptr ds:[7FFEB04EE588],eax     |
00007FFEB00DEE95                   | E8 36 C1 1C 00                | call fermxj.7FFEB02AAFD0                |
00007FFEB00DEE9A                   | E8 A1 41 00 00                | call fermxj.7FFEB00E3040                |
00007FFEB00DEE9F                   | 48 8D 0D 7A 4E 23 00          | lea rcx,qword ptr ds:[7FFEB0313D20]     |
00007FFEB00DEEA6                   | E8 51 63 1C 00                | call fermxj.7FFEB02A51FC                |
00007FFEB00DEEAB                   | 48 8D 0D DE F6 40 00          | lea rcx,qword ptr ds:[7FFEB04EE590]     |
00007FFEB00DEEB2                   | E8 E3 53 80 00                | call fermxj.7FFEB08E429A                |
00007FFEB00DEEB7                   | 90                            | nop                                     |
00007FFEB00DEEB8                   | 48 83 C4 28                   | add rsp,28                              |
00007FFEB00DEEBC                   | 48 FF 25 55 AA 40 00          | jmp qword ptr ds:[7FFEB04E9918]         |





````