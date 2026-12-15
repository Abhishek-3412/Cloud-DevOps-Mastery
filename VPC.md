
# AWS VPC Creation and EC2 Instance Launch

## Step 1: Create VPC

1. Open AWS Management Console.
2. Search for VPC.
3. Click Create VPC.
4. Enter the following details:

- Name: My-VPC
- IPv4 CIDR: `10.0.0.0/16`

5. Click Create VPC.

## Step 2: Create Subnet

1. Open Subnets.
2. Click Create Subnet.
3. Select My-VPC.
4. Enter:

- Subnet Name: My-Subnet
- Availability Zone: Select any available AZ.
- IPv4 CIDR: `10.0.1.0/24`

5. Click Create Subnet.

## Step 3: Create Route Table

1. Open Route Tables.
2. Click Create Route Table.
3. Enter:

- Name: My-Route
- VPC: My-VPC

4. Click Create Route Table.

## Step 4: Create Internet Gateway

1. Open Internet Gateways.
2. Click Create Internet Gateway.
3. Enter:

- Name: My-Gateway

4. Click Create Internet Gateway.

## Step 5: Attach Internet Gateway

1. Select My-Gateway.
2. Click Actions.
3. Select Attach to VPC.
4. Select My-VPC.
5. Click Attach Internet Gateway.

## Step 6: Configure Route Table

1. Open Route Tables.
2. Select My-Route.
3. Open Routes.
4. Click Edit Routes.
5. Click Add Route.

Enter:

- Destination: `0.0.0.0/0`
- Target: Internet Gateway
- Select: My-Gateway

6. Click Save Changes.

## Step 7: Associate Subnet

1. Select My-Route.
2. Open Subnet Associations.
3. Click Edit Subnet Associations.
4. Select My-Subnet.
5. Click Save Associations.

## Step 8: Launch EC2 Instance

1. Open EC2 Dashboard.
2. Click Launch Instance.
3. Enter:

- Name: My-EC2
- AMI: Ubuntu Server
- Instance Type: Select an available type.
- Key Pair: Create or select a key pair.

## Step 9: Configure Network Settings

1. Click Edit Network Settings.
2. Select My-VPC.
3. Select My-Subnet.
4. Enable Auto-assign Public IP.

### Security Group Rules

| Type | Port | Source |
|---|---|---|
| SSH | 22 | My IP |
| HTTP | 80 | 0.0.0.0/0 |

5. Click Launch Instance.

## Step 10: Connect to Ubuntu Server

1. Open EC2 Dashboard.
2. Select My-EC2.
3. Click Connect.
4. Select SSH Client.
5. Copy the SSH command.

### Open Windows CMD

Navigate to Downloads:

```bash
cd Downloads
```

Run the SSH command copied from AWS.

Type:

```bash
yes
```

Press Enter.

Successfully connected to Ubuntu Server!

## Step 11: AWS VPC Architecture

```text
              INTERNET
                  |
                  |
          INTERNET GATEWAY
                  |
                  |
            ROUTE TABLE
           0.0.0.0/0
                  |
                  |
          MY-VPC (10.0.0.0/16)
                  |
                  |
        MY-SUBNET (10.0.1.0/24)
                  |
                  |
            EC2 INSTANCE
             UBUNTU
                  |
                  |
             SSH ACCESS
```

## Step 12: AWS Components

| AWS Service | Purpose |
|---|---|
| VPC | Isolated network |
| Subnet | Network segmentation |
| Route Table | Traffic routing |
| Internet Gateway | Internet connectivity |
| Security Group | Network firewall |
| EC2 | Virtual server |
| SSH | Secure server connection |

## Practical Result

Successfully created a custom VPC, subnet, route table, and Internet Gateway. Launched an Ubuntu EC2 instance and connected to the server using SSH.
