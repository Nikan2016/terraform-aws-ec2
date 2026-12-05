# terraform-aws-ec2
this is our first module

cat <<'EOF' > main.tf
module "ec2" {
  source  = "Nikan2016/ec2/aws"
}

EOF