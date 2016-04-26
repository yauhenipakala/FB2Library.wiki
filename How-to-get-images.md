## Converting

```csharp
// Example method for Windows Phone 8.1+
public async Task<BitmapImage> ConvertToBitmapImage(byte[] image)
{
	// converting stream
	InMemoryRandomAccessStream ras = new InMemoryRandomAccessStream();
	var memoryStream = new MemoryStream(image);
	await memoryStream.CopyToAsync(ras.AsStreamForWrite());

	// create BitmapImage
	var bitmapImage = new BitmapImage();
	await bitmapImage.SetSourceAsync(ras);
	return bitmapImage;
}
```

#### Get image from [book `ImageLine`](https://github.com/wcoder/FB2Library/wiki/How-to-make-book)
```csharp
// 
var image = ((ImageLine)line);

// create image on wp 8.1 
Image img = new Image();
img.Source = await ConvertToBitmapImage(image.Data);
```


#### Get cover image from `FB2File`
```csharp
var cover = _file.Images.FirstOrDefault(i => i.Key.Contains("cover"));
if (cover.Key != null)
{
	try
	{
		Image img = new Image();
		img.Source = await ConvertToBitmapImage(cover.Value.BinaryData);
		bookContent.Children.Add(img);
	}
	catch (Exception)
	{
	}
}
```


