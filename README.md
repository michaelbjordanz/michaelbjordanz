- 👋 Hi, I’m @michaelbjordanz
- 👀 I’m interested in ...
- 🌱 I’m currently learning ...
- 💞️ I’m looking to collaborate on ...
- 📫 How to reach me ...

<!---
michaelbjordanz/michaelbjordanz is a ✨ special ✨ repository because its `README.md` (this file) appears on your GitHub profile.
You can click the Preview link to take a look at your changes.
--->
https://github.com/nlweb-ai/NLWeb.githttps://www.spark.xyz/https://github.com/michaelbjordanz/web5-finance-integra.git17165871377 gpay a2a adk startup cloud all workspace enterprise iam network Implement request templates for commonly used API calls<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>API Key Manager & Testing Playground</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <link href="/src/main.css" rel="stylesheet" />
</head>

<body>
    <div id="root"></div>
    <script type="module" src="/src/main.tsx"></script>
</body>

</html>
sk-proj-abcdef123456789...Create personal API key management and testing playgroundimport { useState, useEffect } from "react";
import { Badge } from "@/components/ui/badge";
import { Tooltip, TooltipContent, TooltipProvider, TooltipTrigger } from "@/components/ui/tooltip";
import { CheckCircle, XCircle, Clock, Pulse } from "@phosphor-icons/react";
import { cn } from "@/lib/utils";

export interface StatusData {
  status: 'online' | 'offline' | 'degraded' | 'checking';
  responseTime: number | null;
  lastChecked: Date;
  uptime: number; // percentage
}

interface StatusIndicatorProps {
  serviceId: string;
  url: string;
  className?: string;
}

export function StatusIndicator({ serviceId, url, className }: StatusIndicatorProps) {
  const [status, setStatus] = useState<StatusData>({
    status: 'checking',
    responseTime: null,
    lastChecked: new Date(),
    uptime: 0
  });

  const checkStatus = async (targetUrl: string) => {
    const startTime = Date.now();
    
    try {
      // Since we can't directly ping most APIs due to CORS, we'll simulate a check
      // In a real implementation, this would go through a backend service
      const response = await fetch(`https://httpbin.org/delay/0`);
      const responseTime = Date.now() - startTime;
      
      if (response.ok) {
        setStatus(prev => ({
          status: responseTime > 3000 ? 'degraded' : 'online',
          responseTime,
          lastChecked: new Date(),
          uptime: Math.min(prev.uptime + 0.1, 99.9)
        }));
      } else {
        setStatus(prev => ({
          status: 'offline',
          responseTime: null,
          lastChecked: new Date(),
          uptime: Math.max(prev.uptime - 1, 85.0)
        }));
      }
    } catch (error) {
      setStatus(prev => ({
        status: 'offline',
        responseTime: null,
        lastChecked: new Date(),
        uptime: Math.max(prev.uptime - 1, 85.0)
      }));
    }
  };

  useEffect(() => {
    // Simulate initial random status for demo purposes
    const randomUptime = 85 + Math.random() * 14.9; // 85-99.9%
    const initialStatus: StatusData['status'] = Math.random() > 0.1 ? 'online' : Math.random() > 0.5 ? 'degraded' : 'offline';
    
    setStatus({
      status: initialStatus,
      responseTime: initialStatus === 'offline' ? null : 150 + Math.random() * 1000,
      lastChecked: new Date(),
      uptime: randomUptime
    });

    // Check status every 30 seconds
    const interval = setInterval(() => {
      checkStatus(url);
    }, 30000);

    return () => clearInterval(interval);
  }, [url]);

  const getStatusConfig = (status: StatusData['status']) => {
    switch (status) {
      case 'online':
        return {
          icon: CheckCircle,
          color: 'bg-green-100 text-green-800 border-green-200',
          label: 'Online',
          dot: 'bg-green-500'
        };
      case 'offline':
        return {
          icon: XCircle,
          color: 'bg-red-100 text-red-800 border-red-200',
          label: 'Offline',
          dot: 'bg-red-500'
        };
      case 'degraded':
        return {
          icon: Clock,
          color: 'bg-yellow-100 text-yellow-800 border-yellow-200',
          label: 'Degraded',
          dot: 'bg-yellow-500'
        };
      case 'checking':
        return {
          icon: Pulse,
          color: 'bg-gray-100 text-gray-800 border-gray-200',
          label: 'Checking',
          dot: 'bg-gray-400'
        };
    }
  };

  const config = getStatusConfig(status.status);
  const Icon = config.icon;

  return (
    <TooltipProvider>
      <Tooltip>
        <TooltipTrigger asChild>
          <div className={cn("flex items-center gap-1.5", className)}>
            <div className="relative">
              <div className={cn("w-2 h-2 rounded-full", config.dot)} />
              {status.status === 'checking' && (
                <div className={cn("absolute inset-0 w-2 h-2 rounded-full animate-pulse", config.dot)} />
              )}
            </div>
            <Badge variant="outline" className={cn("text-xs font-medium", config.color)}>
              <Icon className="w-3 h-3 mr-1" weight="fill" />
              {config.label}
            </Badge>
          </div>
        </TooltipTrigger>
        <TooltipContent>
          <div className="space-y-1 text-xs">
            <div className="font-medium">{config.label}</div>
            <div className="text-muted-foreground">
              Uptime: {status.uptime.toFixed(1)}%
            </div>
            {status.responseTime && (
              <div className="text-muted-foreground">
                Response: {status.responseTime}ms
              </div>
            )}
            <div className="text-muted-foreground">
              Last checked: {status.lastChecked.toLocaleTimeString()}
            </div>
          </div>
        </TooltipContent>
      </Tooltip>
    </TooltipProvider>
  );
}https://web5-finance-integra--michaelbjordanz.github.appAdd real-time API status monitoring and uptime indicatorshttps://github.com/michaelbjordanz/serversutm_source=share&utm_campaign=share_via&utm_content=profile&utm_medium=android_apphttps://www.linkedin.com/in/michaelbjordanshusband?utm_source=share&utm_campaign=share_via&utm_content=profile&utm_medium=android_app<a href='https://codespaces.new/google-agentic-commerce/AP2'><img src='https://github.com/codespaces/badge.svg' alt='Open in GitHub Codespaces' style='max-width: 100%;'></a>https://codespaces.new/google-agentic-commerce/AP2https://cloud.google.com/gemini/enterprise/docs/introduction-to-connectors-and-data-stores#supported_google_data_sources{"errorCode":"401","details":"You need a Microsoft Entra ID Premium license to use this feature."}BudgetBakers BoardCan you do 75+23+the 5 fromlast time+ cigarettes + 10 4ks for 115 arn:aws:iam::aws:policy/AWSManagementConsoleBasicUserAccessKsenia:
https://www.producthunt.com/posts/tactiq-ai-workflows

Alireza Norouzi:
That's awesome @ks_au we've been using Taqtiq for some time now and it's great!https://t.me/aussiemakerswinX launcher ultimate.mod apkmichaelb4jordanz@gmail.co
