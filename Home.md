Welcome to the kmpworkmanager wiki!

KMP WorkManager is a production-ready, fault-tolerant library for managing background tasks in Kotlin Multiplatform Mobile (Android & iOS).

It bridges the gap between Android's robust WorkManager and iOS's opportunistic BGTaskScheduler, providing a unified API that handles the complexity of cross-platform background execution so you don't have to.

🚀 Why KMP WorkManager?
"Write Once, Run Everywhere" is great until you hit background tasks.

Android wants transactions and services.

iOS wants short, opportunistic windows and will kill your app if you exceed them.

KMP WorkManager isn't just a wrapper; it's a Smart Orchestrator designed to survive:

Force Quits: Data integrity is protected via atomic writes and CRC32 validation.

OS Limits: "Time-Slicing" strategy preserves iOS "Credit Score" to ensure your tasks actually run.

Corruption: Self-healing mechanisms recover from partial writes (e.g., battery dies during write).

✨ Key Features
🛡️ Production-Grade Stability (v2.3.0+)
O(1) Append-Only Queue: High-performance custom queue for iOS without SQLite dependencies.

Fault Tolerance: Magic Header & CRC32 checks prevent crash loops from corrupt data.

Fail-Open Strategy: Gracefully handles Android 14+ permissions and custom ROM quirks (Xiaomi, Vivo).

⚡ Powerful Task Management
Task Chains: Execute complex workflows (Sequential A -> B or Parallel A || B) on both platforms.

Rich Constraints: Define requirements like Network, Charging, or Battery level.

One-Time & Periodic: Support for both single-shot and recurring tasks.

📊 Observability
Persistent Events: Task completion events are stored to disk, ensuring UI updates are never lost even if the app restarts.

Real-time Monitoring: Hooks for logging and analytics.

📚 Documentation & Guides
Everything you need to integrate and master the library:

Getting Started
[Quick Start Guide](https://www.google.com/search?q=quickstart.md) - Get up and running in 5 minutes.

[Platform Setup](https://www.google.com/search?q=platform-setup.md) - Essential configuration for Android (Manifest) and iOS (Info.plist).

Core Concepts
[API Reference](https://www.google.com/search?q=api-reference.md) - Detailed look at enqueue, cancel, and Worker definitions.

[Constraints & Triggers](https://www.google.com/search?q=constraints-triggers.md) - How to control when your tasks run.

[Task Chains](https://www.google.com/search?q=task-chains.md) - Building complex dependency graphs.

Advanced Topics (Recommended)
[iOS Exact Alarm Guide](https://www.google.com/search?q=iOS-EXACT-ALARM-GUIDE.md) - Understanding the difference between Android Alarms and iOS Notifications.

[iOS Best Practices](https://www.google.com/search?q=ios-best-practices.md) - Tips to avoid getting your background tasks throttled by Apple.

[Migration Guide](https://www.google.com/search?q=ios-migration.md) - Moving from Android-centric thinking to KMP background tasks.

📦 Installation
Add the dependency to your commonMain:

'''Kotlin
// build.gradle.kts
commonMain.dependencies {
    implementation("dev.brewkits:kmpworkmanager:2.3.0")
}
Simple Usage Example
Kotlin
// Define a Worker
class UploadWorker : KmpWorker {
    override suspend fun doWork(): Result {
        // Your upload logic
        return Result.success()
    }
}

// Schedule it
val scheduler = KoinPlatform.getKoin().get<BackgroundTaskScheduler>()

scheduler.enqueue(
    id = "upload-logs",
    trigger = TaskTrigger.OneTime(initialDelayMs = 5000), // Run after 5s
    workerClassName = "UploadWorker",
    constraints = Constraints(
        requiresNetwork = true,
        requiresCharging = true
    )
)
'''

🤝 Contributing & Support
Issues: Found a bug? [Open an issue](https://github.com/brewkits/kmpworkmanager/issues)

Discussions: Have questions? [Join the discussion](https://github.com/brewkits/kmpworkmanager/discussions)

Built with ❤️ by Brewkits