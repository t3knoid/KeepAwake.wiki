#Welcome
Welcome to the KeepAwake wiki! KeepAwake is a very simple Windows forms application that will prevent Windows from going to sleep and also prevent the Windows lock screen from coming up. This project is written in C#. I wrote it as a basis to learn C#.

The actual code to keep Windows "awake" is fairly simple. All it is doing is sending a hardware key once in a while to simulate user activity.

Download latest

`<script type="text/javascript">
    $(document).ready(function () {
        GetLatestReleaseInfo();
    });

    function GetLatestReleaseInfo() {
        $.getJSON("https://api.github.com/repos/ShareX/ShareX/releases/latest").done(function (release) {
            var asset = release.assets[0];
            var downloadURL = "https://github.com/ShareX/ShareX/releases/download/" + release.tag_name + "/" + asset.name;
            var downloadCount = 0;
            for (var i = 0; i < release.assets.length; i++) {
                downloadCount += release.assets[i].download_count;
            }
            var releaseInfo = release.name + " was updated " + $.timeago(asset.updated_at) + " and downloaded " + downloadCount + " times.";
            $(".sharex-download").attr("href", downloadURL);
            $(".release-info").text(releaseInfo);
            $(".release-info").fadeIn("slow");
        });
    }
</script>`
#Windows Forms

#Invoke

#Tray Icon (menu)

#Window Interaction

#About Box

#Configuration Files

#Installer