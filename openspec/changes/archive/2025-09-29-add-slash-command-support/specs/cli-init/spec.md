## 新增需求  
### 需求：斜線指令配置  
init 指令應使用共用範本，為支援的編輯器生成斜線指令檔案。  

#### 情境：為 Claude Code 生成斜線指令  
- **當** 使用者在初始化時選擇 Claude Code  
- **則** 建立 `.claude/commands/openspec/proposal.md`、`.claude/commands/openspec/apply.md` 與 `.claude/commands/openspec/archive.md`  
- **並且** 使用共用範本填充每個檔案，使指令文字與其他工具一致  
- **且** 每個範本包含相關 OpenSpec 工作流程階段的指示  

#### 情境：為 Cursor 生成斜線指令  
- **當** 使用者在初始化時選擇 Cursor  
- **則** 建立 `.cursor/commands/openspec-proposal.md`、`.cursor/commands/openspec-apply.md` 與 `.cursor/commands/openspec-archive.md`  
- **並且** 使用共用範本填充每個檔案，使指令文字與其他工具一致  
- **且** 每個範本包含相關 OpenSpec 工作流程階段的指示  

#### 情境：為 OpenCode 生成斜線指令  
- **當** 使用者在初始化時選擇 OpenCode  
- **則** 建立 `.opencode/commands/openspec-proposal.md`、`.opencode/commands/openspec-apply.md` 與 `.opencode/commands/openspec-archive.md`  
- **並且** 使用共用範本填充每個檔案，使指令文字與其他工具一致  
- **且** 每個範本包含相關 OpenSpec 工作流程階段的指示