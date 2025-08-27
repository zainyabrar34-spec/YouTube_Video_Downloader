# YouTube_Video_Downloader
import yt_dlp

def download_video(url):
    ydl_opts = {
        'format': 'mp4',  # No merging needed
        'outtmpl': '/storage/emulated/0/Download/%(title)s.%(ext)s'
    }

    with yt_dlp.YoutubeDL(ydl_opts) as ydl:
        print("Downloading...")
        ydl.download([url])
        print("Download complete!")

link = input("Enter YouTube video link: ")
download_video(link)
