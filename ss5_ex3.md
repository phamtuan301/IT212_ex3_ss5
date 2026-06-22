1. Phân tích các lỗ hổng nghiêm trọng của mã nguồn ban đầu
   Mã nguồn gốc
   public class AccountService {

   private AccountRepository accountRepository;

   public void transfer(Long fromAccountId, Long toAccountId, double amount) {

        Account from = accountRepository.findById(fromAccountId).orElse(null);

        Account to = accountRepository.findById(toAccountId).orElse(null);

        from.setBalance(from.getBalance() - amount);

        to.setBalance(to.getBalance() + amount);

        accountRepository.save(from);

        accountRepository.save(to);
   }
   }
   1.1. Không kiểm tra null
   Account from = accountRepository.findById(fromAccountId).orElse(null);

Nếu tài khoản không tồn tại:

from == null

Dòng dưới sẽ gây:

from.setBalance(...)

⇒ NullPointerException

Trong môi trường Production đây là lỗi Runtime rất nguy hiểm.

1.2. Không kiểm tra số tiền chuyển

Hiện tại cho phép:

transfer(1L, 2L, -1000000);

Kết quả:

from.balance = balance + 1000000
to.balance   = balance - 1000000

Tức là chuyển tiền âm.

Sai nghiệp vụ nghiêm trọng.

1.3. Không kiểm tra số dư

Ví dụ:

Tài khoản A: 1.000.000

Chuyển:
5.000.000

Kết quả:

Số dư = -4.000.000

Cho phép âm tài khoản.

1.4. Không có Transaction

Đây là lỗi nghiêm trọng nhất.

Ví dụ:

accountRepository.save(from);

thành công.

Sau đó:

accountRepository.save(to);

lỗi Database.

Kết quả:

A bị trừ tiền
B không nhận tiền

Tiền biến mất.

Vi phạm tính:

Atomicity (ACID)
1.5. Không có Exception chuyên biệt

Hiện tại chỉ ném:

NullPointerException

hoặc

DataAccessException

Khó xử lý.

Nên có:

AccountNotFoundException
InsufficientBalanceException
InvalidAmountException
1.6. Không có Logging

Không ghi nhận:

Ai chuyển tiền
Từ đâu
Bao nhiêu
Thành công hay thất bại

Không đáp ứng:

Audit Trail
Banking Compliance
Troubleshooting
1.7. Dùng double cho tiền tệ
double amount

Ví dụ:

0.1 + 0.2

Kết quả:

0.30000000000000004

Trong tài chính phải dùng:

BigDecimal
2. Chuỗi Prompt cải tiến 3 vòng
   Vòng 1 – Robustness
   Writing

Bạn là Senior Java Developer.

Hãy refactor đoạn code chuyển tiền ngân hàng sau theo hướng tăng độ an toàn (Robustness).

Yêu cầu:

Kiểm tra tài khoản nguồn tồn tại.
Kiểm tra tài khoản đích tồn tại.
Kiểm tra số tiền chuyển > 0.
Kiểm tra số dư tài khoản nguồn đủ để chuyển.
Không sử dụng NullPointerException.
Tạo các Custom Exception:
AccountNotFoundException
InvalidAmountException
InsufficientBalanceException
Giải thích lý do của từng thay đổi.

Chưa cần Transaction và Logging ở bước này.

Vòng 2 – Maintainability / Clean Code
Writing

Tiếp tục cải tiến đoạn code ở vòng trước.

Yêu cầu:

Chuyển thành Spring Boot Service.
Sử dụng @Service.
Sử dụng Constructor Injection với Lombok @RequiredArgsConstructor.
Bổ sung @Transactional để đảm bảo ACID.
Sử dụng Lombok @Slf4j.
Log các sự kiện:
Bắt đầu chuyển tiền
Chuyển tiền thành công
Chuyển tiền thất bại
Sử dụng BigDecimal thay cho double.
Giải thích tại sao @Transactional giúp tránh mất tiền khi lỗi xảy ra giữa quá trình save.
Vòng 3 – Context-Specific Tuning
Writing

Tiếp tục cải tiến phiên bản hiện tại.

Yêu cầu:

Không trả về void.
Tạo DTO TransactionResult gồm:
transactionId
fromAccountId
toAccountId
amount
status
message
Khi chuyển tiền thành công trả về TransactionResult.
Viết JUnit 5 + Mockito Test.
Viết test case:

"Chuyển tiền thất bại do không đủ số dư"

Kiểm tra:
Exception được ném đúng.
Không có lệnh save() nào được gọi.

Giải thích từng test assertion.

3. Mã nguồn Java đã tối ưu
   Custom Exceptions
   public class AccountNotFoundException extends RuntimeException {

   public AccountNotFoundException(Long id) {
   super("Account not found: " + id);
   }
   }
   public class InvalidAmountException extends RuntimeException {

   public InvalidAmountException(String message) {
   super(message);
   }
   }
   public class InsufficientBalanceException extends RuntimeException {

   public InsufficientBalanceException(String message) {
   super(message);
   }
   }
   TransactionResult DTO
   import lombok.Builder;
   import lombok.Data;

import java.math.BigDecimal;

@Data
@Builder
public class TransactionResult {

    private String transactionId;

    private Long fromAccountId;

    private Long toAccountId;

    private BigDecimal amount;

    private String status;

    private String message;
}
AccountService tối ưu
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.math.BigDecimal;
import java.util.UUID;

@Slf4j
@Service
@RequiredArgsConstructor
public class AccountService {

    private final AccountRepository accountRepository;

    @Transactional
    public TransactionResult transfer(
            Long fromAccountId,
            Long toAccountId,
            BigDecimal amount) {

        log.info(
                "Transfer started from={} to={} amount={}",
                fromAccountId,
                toAccountId,
                amount
        );

        if (amount == null ||
                amount.compareTo(BigDecimal.ZERO) <= 0) {

            throw new InvalidAmountException(
                    "Amount must be greater than zero"
            );
        }

        Account from = accountRepository
                .findById(fromAccountId)
                .orElseThrow(() ->
                        new AccountNotFoundException(fromAccountId));

        Account to = accountRepository
                .findById(toAccountId)
                .orElseThrow(() ->
                        new AccountNotFoundException(toAccountId));

        if (from.getBalance().compareTo(amount) < 0) {

            throw new InsufficientBalanceException(
                    "Insufficient balance"
            );
        }

        from.setBalance(
                from.getBalance().subtract(amount)
        );

        to.setBalance(
                to.getBalance().add(amount)
        );

        accountRepository.save(from);
        accountRepository.save(to);

        log.info(
                "Transfer successful from={} to={} amount={}",
                fromAccountId,
                toAccountId,
                amount
        );

        return TransactionResult.builder()
                .transactionId(UUID.randomUUID().toString())
                .fromAccountId(fromAccountId)
                .toAccountId(toAccountId)
                .amount(amount)
                .status("SUCCESS")
                .message("Transfer completed")
                .build();
    }
}
4. JUnit Test – Chuyển tiền thất bại do không đủ số dư
   import org.junit.jupiter.api.Test;
   import org.junit.jupiter.api.extension.ExtendWith;
   import org.mockito.InjectMocks;
   import org.mockito.Mock;
   import org.mockito.junit.jupiter.MockitoExtension;

import java.math.BigDecimal;
import java.util.Optional;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
class AccountServiceTest {

    @Mock
    private AccountRepository accountRepository;

    @InjectMocks
    private AccountService accountService;

    @Test
    void transfer_shouldThrowException_whenBalanceIsInsufficient() {

        Account from = new Account();
        from.setId(1L);
        from.setBalance(new BigDecimal("1000000"));

        Account to = new Account();
        to.setId(2L);
        to.setBalance(new BigDecimal("500000"));

        when(accountRepository.findById(1L))
                .thenReturn(Optional.of(from));

        when(accountRepository.findById(2L))
                .thenReturn(Optional.of(to));

        InsufficientBalanceException exception =
                assertThrows(
                        InsufficientBalanceException.class,
                        () -> accountService.transfer(
                                1L,
                                2L,
                                new BigDecimal("5000000")
                        )
                );

        assertEquals(
                "Insufficient balance",
                exception.getMessage()
        );

        verify(accountRepository, never())
                .save(any(Account.class));
    }
}