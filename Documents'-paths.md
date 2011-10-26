These are the paths used in social_stream-documents:

<table>
<tr>
<th>Path</th>
<th>Ruby code</th>
<th>Purpose</th>
</tr>
<tr>
<td>
/documents/1
</td>
<td>
polymorphic_path(document)
</td>
<td>
Show the HTML view of the document
</td>
</tr>
<tr>
<td>
/documents/1/download
</td>
<td>
download_document_path document
</td>
<td>
Get the original file from the document
</td>
</tr>
<tr>
<td>
/pictures/1
</td>
<td>
polymorphic_path(picture)
</td>
<td>
Show the HTML view of the picture
</td>
</tr>
<tr>
<td>
/documents/1/download
</td>
<td>
download_document_path picture
</td>
<td>
Get the original file from the picture
</td>
</tr>
<tr>
<td>
/pictures/1.png?style=thumb0
</td>
<td>
polymorphic_path picture, :format => picture.format, :style => 'thumb0'
</td>
<td>
Get a thumbnail from the picture
</td>
</tr>
<tr>
<td>
/audios/1
</td>
<td>
polymorphic_path(audio)
</td>
<td>
Show the HTML view of the audio
</td>
</tr>
<tr>
<td>
/documents/1/download
</td>
<td>
download_document_path audio
</td>
<td>
Get the original file from the audio
</td>
</tr>
<tr>
<td>
/videos/1
</td>
<td>
polymorphic_path(video)
</td>
<td>
Show the HTML view of the video
</td>
</tr>
<tr>
<td>
/documents/1/download
</td>
<td>
download_document_path video
</td>
<td>
Get the original file from the video
</td>
</tr>
<tr>
<td>
/videos/1.flv
</td>
<td>
polymorphic_path(video, :format => :flv)
</td>
<td>
Get the video in FLV format
</td>
</tr>
<tr>
<td>
/videos/1.webm
</td>
<td>
polymorphic_path(video, :format => :webm)
</td>
<td>
Get the video in WebM format
</td>
</tr>
<tr>
<td>
/videos/1.png?style=thumb0
</td>
<td>
polymorphic_path video, :format => :png, :style => 'thumb0'
</td>
<td>
Get a thumbnail from the video
</td>
</tr>
</table>
