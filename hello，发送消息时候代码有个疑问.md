 return new MessageSender() {
            {
                retryCache.setSender(this);
            }
每次发送消息的时候，都执行retryCache的startRetry();而这又是开启一个线程进行处理，会不会有开启过多线程的问题？
