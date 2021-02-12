Requires go and make, clone the repo and then:
    
    cd /path/to/repo
    make agent

To install it as a systemd service:

    sudo make install_agent

To run it manually:

    sudo ./_build/shieldwall-agent -config agent.yaml
