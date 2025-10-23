## API 接口

### 服务器端事件

#### 1. 监禁玩家
```lua
-- 事件名称: wasabi_police:server:sendToJail
-- 参数: target (玩家ID), time (监禁时间，单位：分钟)
TriggerServerEvent('wasabi_police:server:sendToJail', targetPlayerId, jailTimeInMinutes)
```

#### 2. 释放玩家
```lua
-- 事件名称: wasabi_police:setJailStatus
-- 参数: status (0 = 释放)
TriggerServerEvent('wasabi_police:setJailStatus', 0)
```

### 客户端事件

#### 1. 监禁玩家（客户端）
```lua
-- 事件名称: wasabi_police:jailPlayer
-- 参数: time (监禁时间，单位：分钟)
TriggerEvent('wasabi_police:jailPlayer', jailTimeInMinutes)
```

#### 2. 释放玩家（客户端）
```lua
-- 事件名称: wasabi_police:releaseFromJail
TriggerEvent('wasabi_police:releaseFromJail')
```

### 导出函数

#### 检查玩家监狱状态
```lua
-- 函数名称: IsPlayerInJail
-- 参数: target (玩家ID)
-- 返回: 监狱时间（分钟）或 false
local jailTime = exports['wasabi_police']:IsPlayerInJail(playerId)
```

## 使用示例

### 在其他插件中监禁玩家

```lua
-- 示例1: 监禁玩家
local function jailPlayer(targetId, time)
    -- 检查玩家是否已在监狱中
    local currentJailTime = exports['wasabi_police']:IsPlayerInJail(targetId)
    if currentJailTime then
        print("玩家已经在监狱中，剩余时间: " .. currentJailTime .. " 分钟")
        return
    end
    
    -- 监禁玩家
    TriggerServerEvent('wasabi_police:server:sendToJail', targetId, time)
    print("玩家已被监禁 " .. time .. " 分钟")
end

-- 示例2: 释放玩家
local function releasePlayer(targetId)
    TriggerServerEvent('wasabi_police:setJailStatus', 0)
    print("玩家已被释放")
end

-- 示例3: 检查监狱状态
local function checkJailStatus(targetId)
    local jailTime = exports['wasabi_police']:IsPlayerInJail(targetId)
    if jailTime then
        print("玩家在监狱中，剩余时间: " .. jailTime .. " 分钟")
    else
        print("玩家不在监狱中")
    end
end
```

### 集成到其他系统

```lua
-- 在法院系统中使用
RegisterNetEvent('court:sentencePlayer', function(targetId, sentence)
    local jailTime = sentence * 60 -- 转换为分钟
    TriggerServerEvent('wasabi_police:server:sendToJail', targetId, jailTime)
end)

-- 在管理系统中使用
RegisterCommand('jail', function(source, args)
    local targetId = tonumber(args[1])
    local time = tonumber(args[2])
    
    if not targetId or not time then
        print("用法: /jail [玩家ID] [时间(分钟)]")
        return
    end
    
    TriggerServerEvent('wasabi_police:server:sendToJail', targetId, time)
end, true)

## 故障排除

### 常见问题

1. **玩家无法被监禁**
   - 检查 `Config.Jail.enabled` 是否为 true
   - 检查 `Config.Jail.BuiltInPrison.enabled` 是否为 true
   - 确认玩家有正确的权限

2. **监狱状态不持久**
   - 检查 `Config.Jail.BuiltInPrison.persistentJail` 是否为 true
   - 确认数据库连接正常
   - 检查数据库表结构

3. **监狱坐标问题**
   - 确认监狱坐标配置正确
   - 检查生成点坐标是否有效
   - 测试释放坐标是否正确

### 调试命令
```lua
-- 检查玩家监狱状态
local jailTime = exports['wasabi_police']:IsPlayerInJail(playerId)
print("监狱状态:", jailTime)

-- 手动释放玩家
TriggerServerEvent('wasabi_police:setJailStatus', 0)
```
