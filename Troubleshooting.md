### Common Issues

**No games showing up**
- **Cause**: Missing IGDB credentials or invalid API keys
- **Solution**: 
  1. Verify IGDB_CLIENT_ID and IGDB_CLIENT_SECRET in `.env`
  2. Check logs for IGDB API errors: `docker-compose logs -f app`
  3. Regenerate credentials at Twitch Developer Console if needed

**Download status not updating**
- **Cause**: Cron jobs not running or hash mismatch
- **Solution**:
  1. Check logs for "Checking download status" messages
  2. Verify torrent client connection in Settings
  3. Ensure torrent hash matches (should be automatic)

**Can't connect to database**
- **Cause**: PostgreSQL not running or wrong credentials
- **Solution**:
  1. Check if database container is running: `docker-compose ps`
  2. Verify DATABASE_URL in `.env` matches your setup
  3. Check database logs: `docker-compose logs -f db`

**Port already in use**
- **Cause**: Another service using port 5000
- **Solution**: Change PORT in `.env` to an available port (e.g., 5001)

**Docker build fails**
- **Cause**: Out of disk space or corrupted cache
- **Solution**: 
  ```bash
  docker system prune -a
  docker-compose build --no-cache
  ```

**Check health status:**
```bash
curl http://localhost:5000/api/health
```

**Enable debug logging:**
Add to `.env`:
```env
LOG_LEVEL=debug
```

### Getting Help

- **Issues**: [GitHub Issues](https://github.com/Doezer/Questarr/issues)
- **Discussions**: [GitHub Discussions](https://github.com/Doezer/Questarr/discussions)