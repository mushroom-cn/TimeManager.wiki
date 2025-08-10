

### Android TV 观看时间管理应用需求文档

---

#### **一、产品概述**
**目标**：为 Android TV 开发一款家长控制类应用，通过定时锁屏和扫码解锁功能，帮助用户管理电视观看时间。  
**核心功能**：
1. 开机自启，自动检查用户配置并执行锁屏逻辑。
2. 支持设置单次观看时长、每日观看次数（默认 2 次/天，30 分钟/次）。
3. 超时后通过画中画（PIP）悬浮窗锁屏，生成动态二维码供手机扫码解锁。
4. 手机端扫码后远程修改配置或解锁。

---

#### **二、功能需求详述**
##### **1. 开机自启与定时任务**
| 功能点 | 描述 |
|--------|------|
| **自启动** | 设备开机后自动启动应用，检查当日剩余观看次数和剩余时间。 |
| **锁屏触发** | 若剩余次数或时间为零，立即进入锁屏状态；否则设置定时器，在剩余时间耗尽时锁屏。 |
| **配置持久化** | 用户配置需持久化存储，支持设备重启后恢复状态。 |

##### **2. 用户配置管理**
| 参数 | 默认值 | 说明 |
|------|--------|------|
| `id` | auto | 记录id｜
| `createDateTime` | now | 记录创建时间｜
| `dailyMaxSessions` | 2 | 每日最大观看次数 |
| `sessionDurationMinutes` | 30 | 单次观看时长（分钟） |
| `remainingSessions` | 2 | 当日剩余次数（动态更新） |
| `remainingTimeMinutes` | 30  | 剩余时间（分钟） |
|`lastSessionEndAt`|now|最后更新时间戳|
|`cooldownBetweenSessionsMinutes`|3*60| 两次观看时间间隔（分钟）|

##### **3. 锁屏与悬浮窗**
| 功能点 | 描述 |
|--------|------|
| **画中画悬浮窗** | 超时后以 PIP 模式显示锁屏界面，覆盖在应用上层。 |
| **动态二维码** | 悬浮窗内展示动态生成的二维码，包含唯一会话 ID 和加密令牌。 |
| **直接弹窗模式** | 备选方案：全屏弹窗（适配无 PIP 功能的旧版本系统）。 |

##### **4. 手机端交互**
| 功能点 | 描述 |
|--------|------|
| **扫码解锁** | 手机扫码后跳转至配置页面，输入家长密码后可：br> - 立即解锁<br> - 修改每日次数/单次时长<br> - 重置当日计数 |
| **网络通信** | TV 端内置轻量级 HTTP 服务器，通过二维码传递的 IP 和端口接收手机指令。 |

---

#### **三、技术实现方案**
##### **1. 数据结构设计（Kotlin）**
[Configuration.kt#L10-L25](https://raw.githubusercontent.com/mushroom-cn/TimeManager/refs/heads/master/app/src/main/java/io/github/mushroom_cn/timemanager/data/local/entities/Configuration.kt)
```kotlin
// 用户配置数据类
data class UserConfig(
    var dailyMaxSessions: Int = 2,          // 每日最大次数
    var sessionDurationMinutes: Int = 30,   // 单次时长（分钟）
    var remainingSessions: Int = 2,         // 剩余次数
    var remainingTimeMs: Long = 30 * 60 * 1000, // 剩余时间（毫秒）
    var lastUpdateDate: String = ""          // 最后更新时间（YYYY-MM-DD）
)

// 二维码数据实体
data class QRCodePayload(
    val sessionId: String,                  // 唯一会话 ID
    val authToken: String,                  // 加密令牌（JWT）
    val tvIp: String,                       // TV 本地 IP 地址
    val port: Int = 8080                    // 本地 HTTP 服务端口
)
```

##### **2. 关键逻辑实现**
**开机自启与状态检查**：
```kotlin
class BootReceiver : BroadcastReceiver() {
    override fun onReceive(context: Context, intent: Intent?) {
        if (intent?.action == Intent.ACTION_BOOT_COMPLETED) {
            val config = loadUserConfig(context)
            if (shouldLockImmediately(config)) {
                startLockScreen(context)
            } else {
                scheduleLockTimer(context, config.remainingTimeMs)
            }
        }
    }

    private fun loadUserConfig(context: Context): UserConfig {
        // 从 SharedPreferences 加载配置
    }
}
```

**定时任务管理**：
```kotlin
object TimerManager {
    fun scheduleLock(context: Context, delayMs: Long) {
        val alarmManager = context.getSystemService(ALARM_SERVICE) as AlarmManager
        val intent = Intent(context, LockAlarmReceiver::class.java)
        val pendingIntent = PendingIntent.getBroadcast(context, 0, intent, FLAG_IMMUTABLE)
        alarmManager.setExact(AlarmManager.ELAPSED_REALTIME_WAKEUP, delayMs, pendingIntent)
    }
}
```

**画中画悬浮窗**：
```kotlin
class LockScreenActivity : AppCompatActivity() {
    private lateinit var qrCodeImageView: ImageView

    override fun onStart() {
        super.onStart()
        enterPictureInPictureMode()
        generateQRCode()
    }

    private fun generateQRCode() {
        val payload = QRCodePayload(
            sessionId = UUID.randomUUID().toString(),
            authToken = JWTUtil.generateToken(),
            tvIp = NetworkUtils.getLocalIpAddress()
        )
        val qrBitmap = QRCodeEncoder.encodeAsBitmap(Gson().toJson(payload))
        qrCodeImageView.setImageBitmap(qrBitmap)
    }
}
```

**本地 HTTP 服务（使用 NanoHTTPD）**：
```kotlin
class TvHttpServer(port: Int) : NanoHTTPD(port) {
    override fun serve(session: IHTTPSession): Response {
        if (session.method == Method.POST && session.uri == "/unlock") {
            val params = parseParams(session)
            if (validateToken(params["token"])) {
                // 发送广播关闭悬浮窗
                sendUnlockBroadcast()
                return newFixedLengthResponse("OK")
            }
        }
        return newFixedLengthResponse(Response.Status.FORBIDDEN, "text/plain", "Denied")
    }
}
```

---

#### **四、安全与兼容性**
| 模块 | 方案 |
|------|------|
| **设备兼容** | 最低支持 Android TV 8.0（API 26） |

---

#### **五、测试用例**
| 场景 | 预期结果 |
|------|----------|
| 开机后剩余次数为 0 | 立即进入锁屏状态 |
| 手机扫码提交解锁请求 | 悬浮窗 3 秒内关闭，TV 恢复播放 |

---

**文档附录**：  
- QR 码生成库：`com.journeyapps:zxing-android-embedded`  
- 网络通信库：`org.nanohttpd:nanohttpd`  
- 定时任务：`AlarmManager` + `BroadcastReceiver`