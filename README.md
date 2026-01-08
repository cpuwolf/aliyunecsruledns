# Alibaba Cloud ECS Security Group Rule Auto-Update Tool

Automatically retrieves DNS name and updates it as the source address in Alibaba Cloud ECS security group rules.

## Features

- Automatically retrieves current public IP address
- Supports DNS name resolution (resolve DNS name to IP address)
- Updates Alibaba Cloud ECS security group rules
- Supports deleting old rules and adding new rules

## Installation

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Configure Environment Variables

Set the following environment variables:

**Linux/macOS:**
```bash
export ALIBABA_CLOUD_ACCESS_KEY_ID=your_access_key_id
export ALIBABA_CLOUD_ACCESS_KEY_SECRET=your_access_key_secret
```

**Windows:**
```cmd
set ALIBABA_CLOUD_ACCESS_KEY_ID=your_access_key_id
set ALIBABA_CLOUD_ACCESS_KEY_SECRET=your_access_key_secret
```

## Usage

### Basic Usage

**Using public IP (default):**
```bash
python update_security_group.py \
    --region-id cn-hangzhou \
    --security-group-id sg-xxxxxxxxxxxxx \
    --port-range 22/22
```

**Using DNS name:**
```bash
python update_security_group.py \
    --region-id cn-hangzhou \
    --security-group-id sg-xxxxxxxxxxxxx \
    --port-range 22/22 \
    --dns-name example.com
```

**Using DNS name with custom DNS server:**
```bash
python update_security_group.py \
    --region-id cn-hangzhou \
    --security-group-id sg-xxxxxxxxxxxxx \
    --port-range 22/22 \
    --dns-name example.com \
    --dns-server 8.8.8.8
```

### Parameters

- `--region-id` (required): Alibaba Cloud region ID, e.g., `cn-hangzhou`
- `--security-group-id` (required): Security group ID
- `--port-range` (required): Port range, e.g., `22/22`, `80/80`, `443/443`
- `--ip-protocol` (optional): IP protocol, default: `tcp`
- `--description` (optional): Rule description, default: `Auto-updated from home IP`
- `--endpoint` (optional): Endpoint address (auto-generated if not specified)
- `--dns-name` (optional): DNS name to resolve to IP address. If provided, the script will resolve the DNS name instead of retrieving the public IP
- `--dns-server` (optional): Custom DNS server address (e.g., `8.8.8.8`). Only effective when using dnspython library

## Docker Usage

### Build and Run

**Using Docker directly:**
```bash
# Build image
docker build -t pyaliyun-ecs-rule .

# Run container
docker run --rm \
  -e ALIBABA_CLOUD_ACCESS_KEY_ID=your_access_key_id \
  -e ALIBABA_CLOUD_ACCESS_KEY_SECRET=your_access_key_secret \
  pyaliyun-ecs-rule \
  --region-id cn-hangzhou \
  --security-group-id sg-xxxxxxxxxxxxx \
  --port-range 22/22
```

**Using Docker Compose:**
```bash
# Create .env file with your credentials
echo "ALIBABA_CLOUD_ACCESS_KEY_ID=your_access_key_id" > .env
echo "ALIBABA_CLOUD_ACCESS_KEY_SECRET=your_access_key_secret" >> .env

# Build and run all services
docker-compose up --build

# Or run in detached mode
docker-compose up -d --build

# View logs
docker-compose logs

# View logs for a specific service
docker-compose logs mongodb-rule
docker-compose logs ssh-rule

# Follow logs in real-time
docker-compose logs -f

# Stop services
docker-compose down
```

The `docker-compose.yml` file includes two services:
- `mongodb-rule`: Updates MongoDB port (27017) rule
- `ssh-rule`: Updates SSH port (22) rule

Both services will:
- Resolve the DNS name `www.msfs.vip` and update the same security group with different port rules
- **Run automatically every 10 minutes** (scheduled task)
- Execute immediately when started, then repeat every 10 minutes
- Keep running in the background (use `restart: unless-stopped` policy)

## How It Works

1. Retrieves IP address:
   - If `--dns-name` is provided: Resolves the DNS name to an IP address
     - Uses dnspython library (if available) for more robust DNS resolution
     - Falls back to socket.gethostbyname if dnspython is not available
     - Supports custom DNS server via `--dns-server` parameter
   - Otherwise: Retrieves your current public IP address
2. Queries existing matching rules in the security group
3. Deletes old matching rules
4. Adds a new rule with the resolved/retrieved IP address

## DNS Resolution

The script supports multiple DNS resolution methods:
- **dnspython** (recommended): More robust, supports custom DNS servers, handles CNAME records
- **socket.gethostbyname**: Fallback method, uses system DNS settings

If DNS resolution fails, the script will provide detailed error messages and suggestions for troubleshooting.

## Important Notes

- Ensure your AccessKey has permission to modify security group rules
- Recommended: Use RAM user with `AliyunECSFullAccess` or custom policy including `ecs:AuthorizeSecurityGroup` and `ecs:RevokeSecurityGroup`
- IP addresses are automatically formatted as CIDR (e.g., `1.2.3.4/32`)
- For better DNS resolution, install `dnspython` library: `pip install dnspython`
- If DNS resolution fails, try using a different DNS server (e.g., `--dns-server 8.8.8.8`)

## License

GNU General Public License v3.0
