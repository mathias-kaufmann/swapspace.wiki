Use the following .service file to provide dynamic swapspace for distributions like CoreOS:

	[Unit]
	After=network.target
	[Install]
	WantedBy=multi-user.target
	[Service]
	Restart=always
	ExecStartPre=/usr/bin/mkdir -p /var/lib/swapspace
	ExecStartPre=/usr/bin/curl -sLo /run/swapspace https://github.com/mathias-kaufmann/swapspace/releases/download/1.10/swapspace
	ExecStartPre=/usr/bin/chmod 0500 /run/swapspace
	ExecStart=/run/swapspace