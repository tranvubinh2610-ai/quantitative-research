- Đầu tiên , e chọn phái sinh để theo học trong suốt khóa học và trường phái MFT. Về việc tại sao e lại chọn phái sinh , ở phái sinh e cảm thấy bản thân có thể kiến lời từ kể cả khi vị thế tăng hay giảm khác với việc ở chứng khoán cơ sở e chỉ có thể kiếm lời khi các mã cổ phiếu tăng, e có thể dễ bị ảnh hưởng bởi đầu cơ . Về lợi nhuận của phái sinh e nghĩ sẽ cao hơn vì có cơ chế đòn bẩy , tuy nhiên e cũng sẽ chịu rủi ro cao hơn nhưng e thích sự mạo hiểm này của phái sinh . 
- Về việc chọn MFT , e không chọn LFT vì e cảm thấy trường phái này khá ít dataset cũng như trường phái này phù hợp với đầu tư dài hạn , điều này khiến e không phù hợp với LFT . Với HFT , e nghĩ cần 1 hệ thống đủ lớn cũng như có 1 asset phù hợp với trường phái này. MFT là trường phái phù hợp nhất với e vì có dataset không quá nhỏ , đủ để phân tích , phù hợp với đầu tư ngắn hạn và trung hạn ,điều này phù hợp với những người điều kiện kinh tế không quá lớn như e 
- Tiếp theo , backtest là phương pháp đánh giá 1 chiến lược đầu tư dựa trên dataset trong quá khứ để nghiên cứu xem phương pháp đó có hiệu quả trong quá khứ hay không 
- Backtest theo em có thể kiểm tra được những điều sau của 1 chiếc lược đầu tư :
+ Kiểm tra mức độ hiệu quả của chiếc lược với dữ liệu trong quá khứ 
+ Đánh giá rủi ro của chiến lược như mức thua lỗ 
+ Kiểm tra xem chiến lược có ổn định trong từng trường hợp , giai đoạn khác nhau của thị trường hay không 
+ Phát hiện những giả định không hợp lý của chiến lược 

- Với metrics e đang quan tâm các metric sau : 
+ Tổng lợi nhuận thực tế : Tổng lãi từ giao dịch thắng - tổng lỗ từ giao dịch thua - chi phí phát sinh (thuế , phí giao dịch)  
+ return : tiền lãi / tiền vốn x 100%
+ win rate : số giao dịch thắng / tổng số giao dịch x 100%
+ tỉ lệ giữa lãi lỗ trung bình : trung bình lãi / trung bình lỗ (đối với metric e cảm thấy khá quan trọng , winrate có thể k ở mức lạc quan nhưng metric này tốt cũng có 1 số tín hiệu khởi sắc ví dụ chiến lược không đúng quá nhiều nhưng biết đánh trọng số vào lần giao dịch nào ) 
+ drawdown : giá cao nhất - giá thấp nhất theo 1 trend giảm 
