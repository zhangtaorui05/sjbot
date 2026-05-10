进口遥控机器人
从TeleBot导入类型

bot_TOKEN="8651601470:AAGxfdjkvjFKAKnPKMPCEOS6GjsCJ7CQZIQ"
energy_ADDRESS="TQRcC45NzqqFiokvXq3Jwqab8JydNPMzgT"

bot=telebot.TeleBot(BOT_TOKEN)

@bot.message_handler(命令=['开始'])
Def欢迎(消息)：
文本=(
"⚡ TRX能量闪租|TRX兑换\n"
"━━━━━━━━━━━━━━━━━━\n\n"
"💰 转账\n"
"·3.0TRX=1笔能量\n"
"·6.0TRX=2笔能量\n"
"·9.0TRX=3笔能量\n"
"·12.0TRX=4笔能量\n"
"·30.0TRX=10笔能量\n\n"
F"📋 能量地址：<代码>{ENERGY_ADDRESS}</代码>\n\n"
"⚠️ 此为展示模板，不实际发放能量"
    )
标记=类型.InlineKeyboardMarkup(row_width=2)
按钮=[
类型.InlineKeyboardButton("⚡ 能量租赁"，callback_data="energy")，
类型.InlineKeyboardButton("💱 TRX闪兑"，callback_data="swap")，
类型.InlineKeyboardButton("💰 余额充值"，callback_data="topup")，
类型.InlineKeyboardButton("🤖 智能托管"，callback_data="host")，
types.InlineKeyboardButton("📦 笔数套餐"，callback_data="package")，
typees.InlineKeyboardButton("👁️ 地址监听"，callback_data="monitor")，
类型.InlineKeyboardButton("💸 转U一笔=2.0TRX"，callback_data="sendu")，
    ]
markup.add(*按钮)
网上机器人。发送消息(消息)(_message.聊天。ID，text，reply_markup=markup，parse_mode="HTML")

@bot.callback_query_handler(func=lambda调用：正确)
Def回拨(调用)：
响应={
"能源"："⚡ 能量租赁\n\n当前价格：\n·3TRX=1笔\n（模板，不实际发放）"，
"swap"："💱 TRX闪存\n\n模板功能，暂未开放"，
"topup"："💰 余额充值\n\n模板功能，暂未开放"，
"主机"："🤖 智能托管\n\n模板功能，暂未开放"，
"套餐"："📦 笔数套餐\n\n模板功能，暂未开放"，
"monitor"："👁️ 地址监听\n\n模板功能，暂未开放"，
"sendu"："💸 转U一笔=2.0TRX\n\n模板功能，暂未开放"，
    }
bot.answer_callback_query(call.id)
网上机器人。发送消息(呼叫)(_message)。消息。聊天。身份标识，响应。获取(呼叫)。数据，"未知按钮")，parse_mode="HTML")

打印("✅ 能量机器人已启动！")
bot.polling(none_stop=True)#sjbot
