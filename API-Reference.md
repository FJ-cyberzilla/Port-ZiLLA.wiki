# API Issues

"Authentication failed"

Problem: API requests return 401 Unauthorized.

Solution:

```bash
# Check API key configuration
portzilla config show | grep api_key

# Regenerate API key
portzilla config edit
```

"Rate limit exceeded"

Problem: API requests are being throttled.

Solution:

```bash
# Check rate limit settings
portzilla config show | grep rate_limit

# Increase rate limits in configuration
portzilla config edit
```

Logging and Debugging

Enable verbose logging

```bash
# Run with debug output
portzilla scan target --debug

# Set log level via environment
RUST_LOG=debug portzilla scan target

# Check application logs
tail -f logs/portzilla.log
```

Generate debug report

```bash
# Create system information report
portzilla debug-info

# Check application health
portzilla health-check --verbose
```

Recovery Procedures

Database corruption

```bash
# Backup current database
cp data/portzilla.db data/portzilla.db.backup

# Attempt repair
sqlite3 data/portzilla.db "PRAGMA integrity_check;"

# Rebuild if necessary
portzilla db-rebuild
```

Configuration reset

```bash
# Backup current config
cp config/default.toml config/default.toml.backup

# Restore default configuration
portzilla config-reset
```

# Getting Help

If you encounter issues not covered here:

1. Check logs: tail -f logs/portzilla.log
2. Enable debug mode: portzilla --debug [command]
3. Create issue: GitHub Issues
4. Email support: cyberzilla.systems@gmail.com

When reporting issues, please include:

· Port-ZiLLA version
· Operating system and version
· Command used and full output
· Relevant log entries