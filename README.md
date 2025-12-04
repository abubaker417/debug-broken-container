# Build it
docker build -t broken .

# Try to run
docker run -td -p 5000:5000 --name broken broken

# Check status
docker ps -a
# Shows: Exited

# Check logs
docker logs broken
# Shows: can't find ap.py

# Fix the Dockerfile, rebuild, try again
