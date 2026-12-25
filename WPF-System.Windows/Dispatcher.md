`Dispatcher` dùng để gửi thao tác về **UI thread**. Ví dụ, công việc chạy nền xong thì dùng `Dispatcher` để cập nhật `TextBlock`:
    private async void Start_Click(object sender, RoutedEventArgs e)
    {
        await Task.Run(() =>
        {
            // Xử lý nền...

            Dispatcher.Invoke(() =>
            {
                StatusText.Text = "Xong";
            });
        });
    }

`StatusText` là control trong XAML. Cần `Dispatcher` vì code chạy nền không được sửa trực tiếp giao diện WPF.
