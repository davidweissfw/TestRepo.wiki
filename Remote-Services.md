# Description
Description

# Access Service Remotely
After setting up the service we first can use the ConnectionUtil to connect our application.

`ConnectionUtil.connect(args, "<ApplicationName>");`

Afterwards the service can be accessed by using the DSConnection like this:

`DSConnection.getDefault().getRemoteService(Remote<ServiceName>.class)`

See an example implementation which requests the aforementioned engine parameters via the remote service below 


    public class RequestThresholds {

        private static final String LOG_CAT = Log.registerCategory("TEST", "RequestThresholds");

        public static void main(String[] args) throws RemoteException {
            AppStarter.startLog(args, "WebServiceEngine");

            try {
                ConnectionUtil.connect(args, "RequestThreshold");
            } catch (Exception e) {
                Log.fatal(LOG_CAT, String.format("Error connecting to Calypso: %s", e), e);
                System.exit(1);
            }

            Thresholds thresholds = DSConnection.getDefault().getRemoteService(RemoteClassificationConfigService.class)
                    .getConfig();
            thresholds.stream().forEach(t -> System.out.println(t));
        }
    }