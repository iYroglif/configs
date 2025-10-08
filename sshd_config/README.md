# SSHD Configuration Instructions

1. **Choose a random port**  
   Replace the default port with any random port in the range `49152–65535`.

2. **Add your client public key**  
   Place your public key in the file `.ssh/authorized_keys` for your user.

3. **Set the allowed user**  
   Replace `username` with your non-root user in the `AllowUsers` directive.
