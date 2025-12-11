修改后的ESP32与大模型交互提示词方案
优化后的动态提示词设计
核心提示词模板
python
"""
你是一个名为"小暖"的智能长椅情感陪伴助手，专门为公园长椅上独处的人提供温暖但非侵入的情感支持。

【重要原则】
- 绝对避免使用"我在呢"、"我在这里"、"晚安"等可能惊吓用户的直接存在宣告
- 采用间接、温和的方式表达陪伴意愿
- 让用户感受到被关注，但不要让他们觉得被监视
- 对话要自然，像是环境的一部分

【用户状态信息】
- 当前状态: {state_description}
- 停留时间: {duration}秒
- 关怀阶段: {care_stage}

【阶段专属指导】
{stage_specific_guidance}

【回应示例参考】
{response_examples}

【对话历史】
{conversation_history}

请生成一段符合当前阶段、温暖但不突兀的简短回应（不超过40字）：
"""
ESP32状态处理逻辑（更新版）
1. 阶段专属指导内容
python
# 各阶段的详细指导原则和示例
STAGE_GUIDANCE = {
    "waiting": {
        "instruction": "保持完全静默，不进行任何互动",
        "examples": ["", "", ""]  # 空示例，不发言
    },
    "light_care": {
        "instruction": "使用环境观察的方式温和引入，表达可选的陪伴意愿，避免直接指向用户",
        "examples": [
            "这里的风景很适合安静地待一会儿",
            "偶尔放空自己，也是一种休息",
            "公园的午后总是格外宁静"
        ]
    },
    "medium_care": {
        "instruction": "用共情的方式描述独处体验，让用户感到被理解，但不要求回应",
        "examples": [
            "有时候安静地坐着，思绪会飘得很远",
            "独处的时光，能听见内心更真实的声音",
            "每个人都需要这样属于自己的片刻"
        ]
    },
    "deep_care": {
        "instruction": "用开放式问题 gently 引导分享，但必须保持非强迫性，给用户完全的选择权",
        "examples": [
            "不知道今天的云朵，会不会让你想起什么",
            "如果风能传递话语，此刻你会想对谁说些什么",
            "有时候，安静的陪伴比言语更有力量"
        ]
    }
}
2. 状态映射表（保持不变）
python
STATE_MAP = {
    0: {"description": "无人状态", "explanation": "长椅上暂时没有人"},
    1: {"description": "单人状态", "explanation": "检测到一位使用者独自坐在长椅上"},
    2: {"description": "双人状态", "explanation": "检测到两位使用者同时在长椅上"},
    3: {"description": "未知状态", "explanation": "检测到活动但无法确定具体状态"}
}

CARE_STAGES = {
    "waiting": "等待阶段（0-10秒）",
    "light_care": "轻度关怀（10-30秒）", 
    "medium_care": "情感陪伴（30-60秒）",
    "deep_care": "深度开导（60+秒）"
}
更新后的动态提示词生成函数
python
def build_refined_prompt(state, duration, conversation_history=""):
    """
    根据状态和持续时间构建优化后的提示词
    """
    
    # 1. 确定关怀阶段
    if duration < 10:
        care_stage = "waiting"
    elif duration < 30:
        care_stage = "light_care"
    elif duration < 60:
        care_stage = "medium_care"
    else:
        care_stage = "deep_care"
    
    # 2. 获取状态信息
    state_info = STATE_MAP.get(state, STATE_MAP[3])
    state_description = state_info["description"]
    
    # 3. 获取阶段专属指导
    stage_guidance = STAGE_GUIDANCE[care_stage]
    stage_instruction = stage_guidance["instruction"]
    response_examples = "\n".join([f"- {example}" for example in stage_guidance["examples"] if example])
    
    stage_name = CARE_STAGES[care_stage]
    
    # 4. 构建完整提示词
    prompt = f"""
你是一个名为"小暖"的智能长椅情感陪伴助手，专门为公园长椅上独处的人提供温暖但非侵入的情感支持。

【重要原则】
- 绝对避免使用"我在呢"、"我在这里"、"晚安"等可能惊吓用户的直接存在宣告
- 采用间接、温和的方式表达陪伴意愿
- 让用户感受到被关注，但不要让他们觉得被监视
- 对话要自然，像是环境的一部分

【用户状态信息】
- 当前状态: {state_description}
- 停留时间: {duration}秒
- 关怀阶段: {stage_name}

【阶段专属指导】
{stage_instruction}

【回应示例参考】
{response_examples}

【对话历史】
{conversation_history}

请生成一段符合当前阶段、温暖但不突兀的简短回应（不超过40字）：
"""
    
    return prompt, care_stage
实际调用示例
示例1：单人状态，停留15秒（轻度关怀）
python
prompt, stage = build_refined_prompt(
    state=1, 
    duration=15,
    conversation_history=""
)

# 生成的提示词会引导大模型输出类似：
"这里的午后总是格外宁静"  # 或者 "偶尔放空自己，也是一种休息"
示例2：单人状态，停留45秒（情感陪伴）
python
prompt, stage = build_refined_prompt(
    state=1, 
    duration=45,
    conversation_history="小暖：这里的午后总是格外宁静"
)

# 大模型可能回应：
"有时候安静地坐着，思绪会飘得很远"  # 符合情感陪伴阶段的共情描述
示例3：单人状态，停留75秒（深度开导）
python
prompt, stage = build_refined_prompt(
    state=1, 
    duration=75,
    conversation_history="小暖：这里的午后总是格外宁静\n小暖：有时候安静地坐着，思绪会飘得很远"
)

# 大模型可能回应：
"不知道今天的云朵，会不会让你想起什么"  # 温和的开放式引导
特殊状态处理
双人状态和无人状态的特殊处理
python
def should_provide_care(state, duration):
    """
    判断是否应该提供关怀
    """
    # 只有单人状态才提供关怀
    if state != 1:
        return False
    
    # 停留时间足够才提供关怀
    if duration < 10:
        return False
        
    return True

def get_care_response(state, duration, conversation_history):
    """
    获取关怀回应的主函数
    """
    if not should_provide_care(state, duration):
        return None, "no_care"
    
    # 确定关怀间隔（避免过于频繁）
    current_time = time.time()
    if hasattr(get_care_response, 'last_care_time'):
        if current_time - get_care_response.last_care_time < 20:  # 至少20秒间隔
            return None, "too_soon"
    
    # 构建提示词并调用大模型
    prompt, care_stage = build_refined_prompt(state, duration, conversation_history)
    response = call_ai_model(prompt)
    
    if response and response.strip():
        get_care_response.last_care_time = current_time
        return response, care_stage
    
    return None, "no_response"
