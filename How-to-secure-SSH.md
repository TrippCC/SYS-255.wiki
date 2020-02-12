1. ssh into dhcp01-masontripp from ad01-sys255-mason.tripp
2. input: sudo -i
3. input: vi /etc/ssh/sshd_config
4. Find where it says "PermitRootLogin yes"
5. Input ":w" while hovering over "yes"
6. Change to "no" and delete "#"
7. restart the dhcp01-masontripp with: sudo shutdown -r 0

