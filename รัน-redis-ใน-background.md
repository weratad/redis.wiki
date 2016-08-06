redis-server --daemonize yes

ดูว่ารันไหม
ps aux | grep redis-server

จากนั้น ทดสอบ
redis-cli ping