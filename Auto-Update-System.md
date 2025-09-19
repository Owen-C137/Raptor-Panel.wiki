# Raptor Panel Auto-Update System Documentation

**Version:** 1.1.0+  
**Last Updated:** September 19, 2025

## 🚀 Overview

Raptor Panel features a cutting-edge **automatic update system** that allows users to update their panel directly from the admin interface. No more manual downloads, file transfers, or complex update procedures - everything happens with a single click!

The system pulls updates directly from the [Owen-C137/Raptor-Panel](https://github.com/Owen-C137/Raptor-Panel) GitHub repository, ensuring you always have access to the latest features and security updates.

---

## 🔧 How It Works

### Version Detection System
```mermaid
graph LR
    A[Local Version] --> B[GitHub API Check]
    B --> C[Compare Versions]
    C --> D{New Version?}
    D -->|Yes| E[Show Update Notification]
    D -->|No| F[System Up to Date]
```

1. **Local Version**: Stored in `config/app.php` as `'version' => 'x.x.x'`
2. **Remote Version**: Fetched from GitHub repo's `config/app.php`  
3. **Smart Comparison**: System automatically detects when updates are available

### Update Process Flow

```
🔍 1. Version Check
   ↓ (GitHub API: config/app.php)
   
📋 2. File Comparison  
   ↓ (SHA256 hash comparison)
   
💾 3. Backup Creation
   ↓ (Automatic safety backup)
   
⬇️  4. Download Updates
   ↓ (Direct from GitHub raw API)
   
✅ 5. Apply Changes
   ↓ (Smart file replacement)
   
🎉 6. Update Complete!
```

---

## � How Users Experience Updates

### Automatic Update Detection
Raptor Panel automatically checks for new versions every 24 hours by comparing your local version with the latest release on GitHub. When a new version is detected, you'll see an update notification in your admin dashboard.

### Manual Update Check
Don't want to wait for the automatic check? You can manually check for updates at any time:
1. **Go to Admin Panel** → **System** → **Updates** (or look for "Check for Updates" button)
2. **Click "Check Now"** - System immediately queries GitHub for new releases
3. **Instant Results** - Any available updates will be shown immediately

This is useful when:
- 🚀 You know a new version was just released
- 🔧 You're troubleshooting and want the latest fixes  
- ⏰ You want to update during maintenance windows
- 🧪 You're testing update procedures

### What You'll See
When a new version is available, this notification appears in your admin panel:

```
🔄 Update Available!
Version 1.2.3 is now available (you're running 1.2.2)

New Features:
• Enhanced dashboard analytics
• Improved user management
• Better performance optimizations

[View Full Changelog] [Update Now]
```

### One-Click Update Process

1. **📲 Notification Appears** - You'll see the update banner in your admin panel
2. **📖 Review Changes** - Click "View Full Changelog" to see what's new
3. **🖱️ Click "Update Now"** - Start the automatic update process
4. **⏳ Watch Progress** - Real-time progress bar shows download/install status
5. **✅ Update Complete** - Automatic page refresh with new version
6. **📁 Backup Available** - Automatic backup created for safety

### Safety Features
- ✅ **Automatic Backup** - Previous version backed up before update
- ✅ **Rollback Option** - Can revert if anything goes wrong
- ✅ **Progress Tracking** - Real-time status updates
- ✅ **Error Handling** - Graceful failure with recovery options

---

## ⚙️ Technical Architecture

### Core Services

#### CustomUpdateService
- Checks GitHub repository for new versions
- Compares local vs remote file changes
- Manages the update process flow

#### GitHubFileService  
- Downloads files directly from GitHub raw API
- Handles file integrity verification
- Manages API rate limiting

#### ChangelogService
- Fetches and parses CHANGELOG.md
- Generates "What's New" summaries
- Formats changelog for display

#### BackupService
- Creates automatic backups before updates
- Manages backup retention and cleanup
- Provides rollback functionality

### GitHub API Integration

```php
// Version checking
'https://raw.githubusercontent.com/Owen-C137/Raptor-Panel/main/config/app.php'

// File downloads
'https://raw.githubusercontent.com/Owen-C137/Raptor-Panel/main/{file_path}'

// Changelog
'https://raw.githubusercontent.com/Owen-C137/Raptor-Panel/main/CHANGELOG.md'

// Commit history
'https://api.github.com/repos/Owen-C137/Raptor-Panel/commits?since={date}'
```

### File Integrity System

```php
// SHA256 hash verification
$localHash = hash_file('sha256', $localFile);
$remoteContent = file_get_contents($githubRawUrl);
$remoteHash = hash('sha256', $remoteContent);

if ($localHash !== $remoteHash) {
    // File needs updating
    $filesToUpdate[] = $filePath;
}
```

---

## 🔐 Security & Safety

### Security Features
1. **🔒 HTTPS Only** - All API calls and downloads use secure connections
2. **✅ Checksum Verification** - SHA256 hash verification for all files
3. **👑 Admin Only** - Only root admin users can trigger updates
4. **🛡️ File Exclusions** - Sensitive files never get overwritten
5. **🔄 Backup System** - Automatic backup before every update

### Protected Files
These files are **never** updated to protect your configuration:
```
- storage/                 # User uploads and logs
- .env*                   # Environment configuration  
- config/database.php     # Database credentials
- bootstrap/cache/        # System cache
- *.log                   # Log files
```

### Update Scope
These files **are** updated safely:
```
- app/                    # Application code
- resources/              # Views, assets, translations
- routes/                 # Route definitions  
- config/app.php          # Version updates only
- public/themes/          # Theme files
- addons/                 # Addon files
- database/migrations/    # New migrations only
```

---

## 🛠️ Configuration

### Repository Settings
Located in `config/app.php`:

```php
'update_source' => [
    'github_owner' => 'Owen-C137',
    'github_repo' => 'Raptor-Panel', 
    'branch' => 'main',
    'api_base' => 'https://api.github.com/repos/Owen-C137/Raptor-Panel',
    'raw_base' => 'https://raw.githubusercontent.com/Owen-C137/Raptor-Panel/main',
],
```

### Update Behavior Settings

```php
'update_settings' => [
    'check_interval' => 24,        // Hours between automatic checks
    'auto_backup' => true,         // Create backup before updates
    'require_confirmation' => true, // Show confirmation dialog
    'show_changelog' => true,      // Display changelog preview
],
```

---

## 🚨 Troubleshooting

### Common Issues & Solutions

#### No Update Notifications Appearing
**Possible Causes:** 
- System hasn't checked recently (checks every 24 hours)
- Network connectivity issues
- Already on latest version

**Solutions:** 
- **Manual Check**: Go to Admin Panel → System → Updates and click "Check Now"
- Wait for next automatic check or restart your web server
- Check your internet connection
- Verify current version in admin panel

#### Update Fails During Download
**Cause:** Network issues or temporary GitHub API limits  
**Solution:** System automatically retries; wait a few minutes and try again

#### File Permission Errors During Update
**Cause:** Web server doesn't have write permissions to panel files
**Solution:** Contact your system administrator to fix file permissions:
```bash
# System admin can run:
sudo chown -R www-data:www-data /var/www/pterodactyl
sudo chmod -R 755 /var/www/pterodactyl
```

#### Update Completed But Panel Has Issues
**Solution:** Use the automatic rollback feature:
- Go to Admin Panel > System Settings > Updates
- Click "Rollback to Previous Version"
- Or contact support with error details

### Recovery Commands

```bash
# Check for available updates
php artisan update:check

# Apply pending updates  
php artisan update:apply

# Rollback to previous version
php artisan update:rollback

# Clear update cache
php artisan cache:clear
```

---

## � Behind the Scenes: How Updates Work

### Version Detection Process
1. **Scheduled Check**: Every 24 hours, your panel checks GitHub for new releases
2. **Version Comparison**: Compares your current version with the latest available
3. **Change Analysis**: System analyzes what files have changed since your version
4. **Notification Display**: If updates are found, notification appears in admin dashboard

### Update Installation Process
When you click "Update Now", here's what happens automatically:

```
🔍 1. Pre-Update Verification
   ↓ (Checks system requirements and permissions)
   
💾 2. Automatic Backup Creation
   ↓ (Backs up current installation for safety)
   
📋 3. Download Changed Files  
   ↓ (Downloads only modified files from GitHub)
   
🔧 4. File Replacement
   ↓ (Safely replaces old files with new versions)
   
✅ 5. Post-Update Tasks
   ↓ (Clears caches, runs migrations if needed)
   
🎉 6. Update Complete!
   ↓ (Dashboard refreshes with new version)
```

---

## 📈 Benefits of Auto-Updates

### For Panel Users
- ✅ **One-Click Updates** - No technical knowledge required
- ✅ **Automatic Backups** - Safe updates with rollback options
- ✅ **Real-Time Notifications** - Know immediately when updates are available  
- ✅ **Detailed Changelogs** - See exactly what's new before updating
- ✅ **Zero Downtime** - Updates apply seamlessly
- ✅ **Always Current** - Stay on the latest version with latest features
- ✅ **Security Updates** - Get critical security patches automatically

### For System Administrators
- ✅ **Consistent Installations** - All panel instances can stay current
- ✅ **Reduced Maintenance** - No manual update procedures needed
- ✅ **Backup Management** - Automatic backup retention and cleanup
- ✅ **Rollback Safety** - Easy recovery from any update issues
- ✅ **Progress Monitoring** - Real-time update status and logging

---

## 🎯 Best Practices for Users

### Before Updating
1. **📖 Review the Changelog** - Always check what's new before updating
2. **💾 Backup Your Database** - Create an external database backup for major updates
3. **⏰ Choose Good Timing** - Update during low-traffic periods when possible
4. **🧪 Test Environment** - If you have a staging environment, test there first

### After Updating  
1. **🔍 Check Functionality** - Verify core features work as expected
2. **📊 Monitor Logs** - Watch system logs for any unusual activity
3. **👥 User Testing** - Have team members test key workflows
4. **📞 Support Ready** - Know where to get help if issues arise

### General Tips
1. **🔔 Enable Notifications** - Make sure you see update notifications promptly
2. **📚 Stay Informed** - Read release notes to understand new features
3. **⚡ Keep Current** - Don't skip too many versions - smaller updates are safer
4. **🛡️ External Backups** - Maintain regular backups beyond the automatic ones

---

## 📞 Support

### Getting Help
- 🐛 **Bug Reports**: [GitHub Issues](https://github.com/Owen-C137/Raptor-Panel/issues)
- 💬 **Questions**: GitHub Discussions  
- 📧 **Critical Issues**: Contact via GitHub

### Contributing
- 🔀 **Pull Requests**: Welcome on GitHub
- 📝 **Documentation**: Help improve this wiki
- 🧪 **Testing**: Test updates on different configurations
- 🗣️ **Feedback**: Share your experience with the auto-update system

---

## 🏆 Conclusion

The Raptor Panel Auto-Update System represents a **major advancement** in panel management technology. By eliminating the traditional complexities of manual updates, we've created a system that benefits everyone:

- **Users** get the latest features effortlessly
- **Developers** can ship improvements faster  
- **Administrators** maintain secure, up-to-date systems

This system embodies our commitment to making **powerful server management accessible to everyone**, regardless of technical expertise.

---

*This documentation is automatically updated with each Raptor Panel release. For the latest version, visit our [GitHub repository](https://github.com/Owen-C137/Raptor-Panel).*

**Happy Updating! 🚀**