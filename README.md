# ASP.NET Core MVC Controller Cheatsheet 🚀

Bu rehber, ASP.NET Core MVC projeleri için kapsamlı controller rehberi sağlar. Form işlemleri, Area yönetimi, Authentication ve Authorization konularını kapsar.

## 📋 İçindekiler

- [Temel MVC Controller Yapısı](#-temel-mvc-controller-yapısı)
- [Area Kullanımı](#-area-kullanımı)
- [Authentication & Authorization](#-authentication--authorization)
- [Form İşlemleri ve Model Binding](#-form-i̇şlemleri-ve-model-binding)
- [ViewData, ViewBag, TempData](#-viewdata-viewbag-tempdata)
- [Partial View ve Component Kullanımı](#-partial-view-ve-component-kullanımı)
- [Filtreleme, Sayfalama, Sıralama](#-filtreleme-sayfalama-sıralama)
- [N+1 Problem Çözümleri](#-n1-problem-çözümleri)
- [File Upload İşlemleri](#-file-upload-i̇şlemleri)
- [Select List Dinamik Yükleme](#-select-list-dinamik-yükleme)
- [Custom Model Binding](#-custom-model-binding)
- [Error Handling](#-error-handling)

## 🏗️ Temel MVC Controller Yapısı

### Base Controller
```csharp
public abstract class BaseController : Controller
{
    protected readonly ILogger<BaseController> _logger;
    protected readonly ApplicationDbContext _context;

    public BaseController(ILogger<BaseController> logger, ApplicationDbContext context)
    {
        _logger = logger;
        _context = context;
    }

    protected void AddSuccessMessage(string message)
    {
        TempData["Success"] = message;
    }

    protected void AddErrorMessage(string message)
    {
        TempData["Error"] = message;
    }

    protected void AddModelErrors()
    {
        foreach (var error in ModelState.Values.SelectMany(v => v.Errors))
        {
            AddErrorMessage(error.ErrorMessage);
        }
    }

    protected async Task<List<SelectListItem>> GetCategoriesSelectListAsync()
    {
        return await _context.Categories
            .Where(c => c.IsActive)
            .OrderBy(c => c.Name)
            .Select(c => new SelectListItem 
            { 
                Value = c.Id.ToString(), 
                Text = c.Name 
            })
            .ToListAsync();
    }
}
```

### Ana Controller Örneği
```csharp
public class HomeController : BaseController
{
    private readonly IProductService _productService;
    private readonly ICategoryService _categoryService;

    public HomeController(
        ILogger<HomeController> logger,
        ApplicationDbContext context,
        IProductService productService,
        ICategoryService categoryService) : base(logger, context)
    {
        _productService = productService;
        _categoryService = categoryService;
    }

    // GET: /
    public async Task<IActionResult> Index()
    {
        var featuredProducts = await _productService.GetFeaturedProductsAsync(8);
        var categories = await _categoryService.GetActiveCategoriesAsync();
        
        var viewModel = new HomeViewModel
        {
            FeaturedProducts = featuredProducts,
            Categories = categories
        };

        return View(viewModel);
    }

    // GET: /hakkimizda
    public IActionResult About()
    {
        ViewData["Title"] = "Hakkımızda";
        ViewData["Message"] = "Firmamız hakkında bilgiler.";
        
        return View();
    }

    // GET: /iletisim
    public IActionResult Contact()
    {
        var viewModel = new ContactViewModel();
        return View(viewModel);
    }

    // POST: /iletisim
    [HttpPost]
    [ValidateAntiForgeryToken]
    public async Task<IActionResult> Contact(ContactViewModel model)
    {
        if (!ModelState.IsValid)
        {
            AddModelErrors();
            return View(model);
        }

        try
        {
            // Contact form işlemleri
            await _contactService.SaveContactFormAsync(model);
            
            AddSuccessMessage("Mesajınız başarıyla gönderildi. En kısa sürede dönüş yapacağız.");
            return RedirectToAction(nameof(Contact));
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "İletişim formu gönderilirken hata oluştu");
            AddErrorMessage("Mesajınız gönderilirken bir hata oluştu. Lütfen tekrar deneyin.");
            return View(model);
        }
    }

    // GET: /arama
    public async Task<IActionResult> Search(string q, int? categoryId, int page = 1)
    {
        var searchParams = new SearchParams
        {
            Query = q,
            CategoryId = categoryId,
            Page = page,
            PageSize = 12
        };

        var result = await _productService.SearchProductsAsync(searchParams);
        
        ViewData["SearchQuery"] = q;
        ViewData["Categories"] = await GetCategoriesSelectListAsync();
        
        return View(result);
    }
}
```

## 🗂️ Area Kullanımı

### Admin Area Controller
```csharp
[Area("Admin")]
[Authorize(Roles = "Admin")]
public class DashboardController : BaseController
{
    private readonly IUserService _userService;
    private readonly IOrderService _orderService;

    public DashboardController(
        ILogger<DashboardController> logger,
        ApplicationDbContext context,
        IUserService userService,
        IOrderService orderService) : base(logger, context)
    {
        _userService = userService;
        _orderService = orderService;
    }

    // GET: /admin
    public async Task<IActionResult> Index()
    {
        var dashboardStats = new DashboardViewModel
        {
            TotalUsers = await _userService.GetTotalUsersCountAsync(),
            TotalOrders = await _orderService.GetTotalOrdersCountAsync(),
            PendingOrders = await _orderService.GetPendingOrdersCountAsync(),
            RecentOrders = await _orderService.GetRecentOrdersAsync(10)
        };

        return View(dashboardStats);
    }

    // GET: /admin/kullanicilar
    public async Task<IActionResult> Users(int page = 1, string search = "")
    {
        var users = await _userService.GetUsersPagedAsync(page, 15, search);
        return View(users);
    }
}
```

### Member Area Controller
```csharp
[Area("Member")]
[Authorize]
public class ProfileController : BaseController
{
    private readonly IUserService _userService;
    private readonly IOrderService _orderService;

    public ProfileController(
        ILogger<ProfileController> logger,
        ApplicationDbContext context,
        IUserService userService,
        IOrderService orderService) : base(logger, context)
    {
        _userService = userService;
        _orderService = orderService;
    }

    // GET: /member/profil
    public async Task<IActionResult> Index()
    {
        var userId = User.FindFirstValue(ClaimTypes.NameIdentifier);
        var user = await _userService.GetUserProfileAsync(userId);
        
        return View(user);
    }

    // GET: /member/profil/duzenle
    public async Task<IActionResult> Edit()
    {
        var userId = User.FindFirstValue(ClaimTypes.NameIdentifier);
        var user = await _userService.GetUserForEditAsync(userId);
        
        return View(user);
    }

    // POST: /member/profil/duzenle
    [HttpPost]
    [ValidateAntiForgeryToken]
    public async Task<IActionResult> Edit(EditProfileViewModel model)
    {
        if (!ModelState.IsValid)
        {
            AddModelErrors();
            return View(model);
        }

        try
        {
            var userId = User.FindFirstValue(ClaimTypes.NameIdentifier);
            await _userService.UpdateUserProfileAsync(userId, model);
            
            AddSuccessMessage("Profil bilgileriniz başarıyla güncellendi.");
            return RedirectToAction(nameof(Index));
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Profil güncelleme sırasında hata oluştu");
            AddErrorMessage("Profil güncellenirken bir hata oluştu.");
            return View(model);
        }
    }

    // GET: /member/siparislerim
    public async Task<IActionResult> Orders(int page = 1)
    {
        var userId = User.FindFirstValue(ClaimTypes.NameIdentifier);
        var orders = await _orderService.GetUserOrdersAsync(userId, page, 10);
        
        return View(orders);
    }
}
```

## 🔐 Authentication & Authorization

### Account Controller
```csharp
public class AccountController : BaseController
{
    private readonly UserManager<ApplicationUser> _userManager;
    private readonly SignInManager<ApplicationUser> _signInManager;
    private readonly IEmailService _emailService;

    public AccountController(
        ILogger<AccountController> logger,
        ApplicationDbContext context,
        UserManager<ApplicationUser> userManager,
        SignInManager<ApplicationUser> signInManager,
        IEmailService emailService) : base(logger, context)
    {
        _userManager = userManager;
        _signInManager = signInManager;
        _emailService = emailService;
    }

    // GET: /hesap/giris
    [AllowAnonymous]
    public IActionResult Login(string returnUrl = null)
    {
        ViewData["ReturnUrl"] = returnUrl;
        return View();
    }

    // POST: /hesap/giris
    [HttpPost]
    [AllowAnonymous]
    [ValidateAntiForgeryToken]
    public async Task<IActionResult> Login(LoginViewModel model, string returnUrl = null)
    {
        ViewData["ReturnUrl"] = returnUrl;

        if (!ModelState.IsValid)
        {
            AddModelErrors();
            return View(model);
        }

        var result = await _signInManager.PasswordSignInAsync(
            model.Email, model.Password, model.RememberMe, lockoutOnFailure: false);

        if (result.Succeeded)
        {
            _logger.LogInformation("Kullanıcı giriş yaptı: {Email}", model.Email);
            
            if (!string.IsNullOrEmpty(returnUrl) && Url.IsLocalUrl(returnUrl))
            {
                return Redirect(returnUrl);
            }
            
            return RedirectToAction("Index", "Home");
        }
        
        if (result.IsLockedOut)
        {
            _logger.LogWarning("Kullanıcı hesabı kilitlendi: {Email}", model.Email);
            AddErrorMessage("Hesabınız kilitlendi. Lütfen daha sonra tekrar deneyin.");
            return View(model);
        }

        AddErrorMessage("Geçersiz giriş denemesi.");
        return View(model);
    }

    // GET: /hesap/kayit
    [AllowAnonymous]
    public IActionResult Register()
    {
        return View();
    }

    // POST: /hesap/kayit
    [HttpPost]
    [AllowAnonymous]
    [ValidateAntiForgeryToken]
    public async Task<IActionResult> Register(RegisterViewModel model)
    {
        if (!ModelState.IsValid)
        {
            AddModelErrors();
            return View(model);
        }

        var user = new ApplicationUser
        {
            UserName = model.Email,
            Email = model.Email,
            FirstName = model.FirstName,
            LastName = model.LastName,
            CreatedAt = DateTime.Now
        };

        var result = await _userManager.CreateAsync(user, model.Password);

        if (result.Succeeded)
        {
            // Member rolünü ata
            await _userManager.AddToRoleAsync(user, "Member");

            _logger.LogInformation("Yeni kullanıcı oluşturuldu: {Email}", model.Email);

            // Email doğrulama kodu gönder
            var code = await _userManager.GenerateEmailConfirmationTokenAsync(user);
            var callbackUrl = Url.Action("ConfirmEmail", "Account", 
                new { userId = user.Id, code = code }, protocol: HttpContext.Request.Scheme);

            await _emailService.SendEmailConfirmationAsync(model.Email, callbackUrl);

            await _signInManager.SignInAsync(user, isPersistent: false);
            
            AddSuccessMessage("Hesabınız başarıyla oluşturuldu. Hoş geldiniz!");
            return RedirectToAction("Index", "Home");
        }

        foreach (var error in result.Errors)
        {
            AddErrorMessage(error.Description);
        }

        return View(model);
    }

    // POST: /hesap/cikis
    [HttpPost]
    [ValidateAntiForgeryToken]
    public async Task<IActionResult> Logout()
    {
        await _signInManager.SignOutAsync();
        _logger.LogInformation("Kullanıcı çıkış yaptı.");
        
        AddSuccessMessage("Başarıyla çıkış yaptınız.");
        return RedirectToAction("Index", "Home");
    }

    // GET: /hesap/email-onay
    [AllowAnonymous]
    public async Task<IActionResult> ConfirmEmail(string userId, string code)
    {
        if (userId == null || code == null)
        {
            return RedirectToAction("Index", "Home");
        }

        var user = await _userManager.FindByIdAsync(userId);
        if (user == null)
        {
            AddErrorMessage("Kullanıcı bulunamadı.");
            return View("Error");
        }

        var result = await _userManager.ConfirmEmailAsync(user, code);
        if (result.Succeeded)
        {
            AddSuccessMessage("Email adresiniz başarıyla onaylandı.");
            return View();
        }

        AddErrorMessage("Email onaylama işlemi başarısız.");
        return View("Error");
    }

    // GET: /hesap/erişim-reddedildi
    public IActionResult AccessDenied()
    {
        return View();
    }
}
```

## 📝 Form İşlemleri ve Model Binding

### Product Controller (CRUD Operations)
```csharp
[Authorize(Roles = "Admin,ProductManager")]
public class ProductController : BaseController
{
    private readonly IProductService _productService;
    private readonly ICategoryService _categoryService;
    private readonly IFileService _fileService;

    public ProductController(
        ILogger<ProductController> logger,
        ApplicationDbContext context,
        IProductService productService,
        ICategoryService categoryService,
        IFileService fileService) : base(logger, context)
    {
        _productService = productService;
        _categoryService = categoryService;
        _fileService = fileService;
    }

    // GET: /urunler
    [AllowAnonymous]
    public async Task<IActionResult> Index(int? categoryId, string sortBy = "name", int page = 1)
    {
        var products = await _productService.GetProductsPagedAsync(categoryId, sortBy, page, 12);
        
        ViewData["Categories"] = await _categoryService.GetCategoriesForDropdownAsync();
        ViewData["SelectedCategory"] = categoryId;
        ViewData["SortBy"] = sortBy;
        
        return View(products);
    }

    // GET: /urunler/detay/5
    [AllowAnonymous]
    public async Task<IActionResult> Details(int id)
    {
        var product = await _productService.GetProductWithDetailsAsync(id);
        if (product == null)
        {
            AddErrorMessage("Ürün bulunamadı.");
            return RedirectToAction(nameof(Index));
        }

        return View(product);
    }

    // GET: /urunler/ekle
    public async Task<IActionResult> Create()
    {
        var viewModel = new CreateProductViewModel
        {
            Categories = await _categoryService.GetCategoriesForDropdownAsync(),
            Brands = await _productService.GetBrandsForDropdownAsync()
        };

        return View(viewModel);
    }

    // POST: /urunler/ekle
    [HttpPost]
    [ValidateAntiForgeryToken]
    public async Task<IActionResult> Create(CreateProductViewModel model)
    {
        if (!ModelState.IsValid)
        {
            model.Categories = await _categoryService.GetCategoriesForDropdownAsync();
            model.Brands = await _productService.GetBrandsForDropdownAsync();
            AddModelErrors();
            return View(model);
        }

        try
        {
            // Resim yükleme
            if (model.MainImage != null)
            {
                model.MainImageUrl = await _fileService.SaveImageAsync(model.MainImage, "products");
            }

            var product = new Product
            {
                Name = model.Name,
                Description = model.Description,
                Price = model.Price,
                StockQuantity = model.StockQuantity,
                CategoryId = model.CategoryId,
                BrandId = model.BrandId,
                IsActive = model.IsActive,
                MainImageUrl = model.MainImageUrl,
                CreatedById = User.FindFirstValue(ClaimTypes.NameIdentifier),
                CreatedAt = DateTime.Now
            };

            await _productService.CreateProductAsync(product);
            
            AddSuccessMessage("Ürün başarıyla oluşturuldu.");
            return RedirectToAction(nameof(Index));
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Ürün oluşturulurken hata oluştu");
            
            model.Categories = await _categoryService.GetCategoriesForDropdownAsync();
            model.Brands = await _productService.GetBrandsForDropdownAsync();
            AddErrorMessage("Ürün oluşturulurken bir hata oluştu.");
            
            return View(model);
        }
    }

    // GET: /urunler/duzenle/5
    public async Task<IActionResult> Edit(int id)
    {
        var product = await _productService.GetProductForEditAsync(id);
        if (product == null)
        {
            AddErrorMessage("Ürün bulunamadı.");
            return RedirectToAction(nameof(Index));
        }

        var viewModel = new EditProductViewModel
        {
            Id = product.Id,
            Name = product.Name,
            Description = product.Description,
            Price = product.Price,
            StockQuantity = product.StockQuantity,
            CategoryId = product.CategoryId,
            BrandId = product.BrandId,
            IsActive = product.IsActive,
            MainImageUrl = product.MainImageUrl,
            Categories = await _categoryService.GetCategoriesForDropdownAsync(),
            Brands = await _productService.GetBrandsForDropdownAsync()
        };

        return View(viewModel);
    }

    // POST: /urunler/duzenle/5
    [HttpPost]
    [ValidateAntiForgeryToken]
    public async Task<IActionResult> Edit(int id, EditProductViewModel model)
    {
        if (id != model.Id)
        {
            AddErrorMessage("Geçersiz ürün ID.");
            return RedirectToAction(nameof(Index));
        }

        if (!ModelState.IsValid)
        {
            model.Categories = await _categoryService.GetCategoriesForDropdownAsync();
            model.Brands = await _productService.GetBrandsForDropdownAsync();
            AddModelErrors();
            return View(model);
        }

        try
        {
            // Yeni resim yüklendiyse
            if (model.MainImage != null)
            {
                // Eski resmi sil
                if (!string.IsNullOrEmpty(model.MainImageUrl))
                {
                    await _fileService.DeleteImageAsync(model.MainImageUrl);
                }
                
                model.MainImageUrl = await _fileService.SaveImageAsync(model.MainImage, "products");
            }

            var product = await _productService.GetProductByIdAsync(id);
            if (product == null)
            {
                AddErrorMessage("Ürün bulunamadı.");
                return RedirectToAction(nameof(Index));
            }

            product.Name = model.Name;
            product.Description = model.Description;
            product.Price = model.Price;
            product.StockQuantity = model.StockQuantity;
            product.CategoryId = model.CategoryId;
            product.BrandId = model.BrandId;
            product.IsActive = model.IsActive;
            product.MainImageUrl = model.MainImageUrl;
            product.UpdatedAt = DateTime.Now;
            product.UpdatedById = User.FindFirstValue(ClaimTypes.NameIdentifier);

            await _productService.UpdateProductAsync(product);
            
            AddSuccessMessage("Ürün başarıyla güncellendi.");
            return RedirectToAction(nameof(Index));
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Ürün güncellenirken hata oluştu: {ProductId}", id);
            
            model.Categories = await _categoryService.GetCategoriesForDropdownAsync();
            model.Brands = await _productService.GetBrandsForDropdownAsync();
            AddErrorMessage("Ürün güncellenirken bir hata oluştu.");
            
            return View(model);
        }
    }

    // POST: /urunler/sil/5
    [HttpPost]
    [ValidateAntiForgeryToken]
    public async Task<IActionResult> Delete(int id)
    {
        try
        {
            await _productService.DeleteProductAsync(id);
            AddSuccessMessage("Ürün başarıyla silindi.");
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Ürün silinirken hata oluştu: {ProductId}", id);
            AddErrorMessage("Ürün silinirken bir hata oluştu.");
        }

        return RedirectToAction(nameof(Index));
    }
}
```

## 🔄 ViewData, ViewBag, TempData

### View Data Kullanım Örnekleri
```csharp
public class CategoryController : BaseController
{
    private readonly ICategoryService _categoryService;

    public CategoryController(
        ILogger<CategoryController> logger,
        ApplicationDbContext context,
        ICategoryService categoryService) : base(logger, context)
    {
        _categoryService = categoryService;
    }

    // ViewData Kullanımı
    public async Task<IActionResult> Index()
    {
        var categories = await _categoryService.GetAllCategoriesAsync();
        
        ViewData["Title"] = "Kategoriler";
        ViewData["PageDescription"] = "Tüm ürün kategorileri listesi";
        ViewData["TotalCategories"] = categories.Count;
        
        return View(categories);
    }

    // ViewBag Kullanımı
    public async Task<IActionResult> Details(int id)
    {
        var category = await _categoryService.GetCategoryWithProductsAsync(id);
        if (category == null)
        {
            AddErrorMessage("Kategori bulunamadı.");
            return RedirectToAction(nameof(Index));
        }

        ViewBag.PageTitle = category.Name;
        ViewBag.ProductCount = category.Products.Count;
        ViewBag.RelatedCategories = await _categoryService.GetRelatedCategoriesAsync(id);

        return View(category);
    }

    // ViewData ve ViewBag Karışık Kullanım
    public async Task<IActionResult> Create()
    {
        ViewData["Title"] = "Yeni Kategori";
        ViewBag.ParentCategories = await _categoryService.GetParentCategoriesAsync();
        
        return View();
    }

    [HttpPost]
    [ValidateAntiForgeryToken]
    public async Task<IActionResult> Create(CreateCategoryViewModel model)
    {
        if (!ModelState.IsValid)
        {
            ViewData["Title"] = "Yeni Kategori";
            ViewBag.ParentCategories = await _categoryService.GetParentCategoriesAsync();
            AddModelErrors();
            return View(model);
        }

        try
        {
            await _categoryService.CreateCategoryAsync(model);
            
            // TempData - Redirect sonrası da kullanılabilir
            TempData["Success"] = "Kategori başarıyla oluşturuldu.";
            return RedirectToAction(nameof(Index));
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Kategori oluşturulurken hata oluştu");
            
            ViewData["Title"] = "Yeni Kategori";
            ViewBag.ParentCategories = await _categoryService.GetParentCategoriesAsync();
            AddErrorMessage("Kategori oluşturulurken bir hata oluştu.");
            
            return View(model);
        }
    }
}
```

## 🧩 Partial View ve Component Kullanımı

### Partial View ile Çalışma
```csharp
public class PartialViewController : BaseController
{
    private readonly IProductService _productService;
    private readonly ICartService _cartService;

    public PartialViewController(
        ILogger<PartialViewController> logger,
        ApplicationDbContext context,
        IProductService productService,
        ICartService cartService) : base(logger, context)
    {
        _productService = productService;
        _cartService = cartService;
    }

    // Partial View için Action
    [HttpGet]
    public async Task<IActionResult> _ProductList(int? categoryId, int count = 6)
    {
        var products = await _productService.GetProductsByCategoryAsync(categoryId, count);
        return PartialView("_ProductList", products);
    }

    // Component benzeri Partial
    [HttpGet]
    public async Task<IActionResult> _ShoppingCartSummary()
    {
        var cartItemsCount = 0;
        if (User.Identity.IsAuthenticated)
        {
            var userId = User.FindFirstValue(ClaimTypes.NameIdentifier);
            cartItemsCount = await _cartService.GetCartItemsCountAsync(userId);
        }

        return PartialView("_ShoppingCartSummary", cartItemsCount);
    }

    // Kategori Menüsü Partial
    [HttpGet]
    public async Task<IActionResult> _CategoryMenu()
    {
        var categories = await _categoryService.GetCategoryTreeAsync();
        return PartialView("_CategoryMenu", categories);
    }

    // Dinamik İçerik Yükleme
    [HttpPost]
    public async Task<IActionResult> LoadMoreProducts(int page, int? categoryId)
    {
        var products = await _productService.GetProductsPagedAsync(categoryId, "name", page, 6);
        return PartialView("_ProductGrid", products.Items);
    }
}
```

## 🎛️ Filtreleme, Sayfalama, Sıralama

### Gelişmiş Filtreleme Controller
```csharp
public class FilterController : BaseController
{
    private readonly IProductService _productService;
    private readonly ICategoryService _categoryService;

    public FilterController(
        ILogger<FilterController> logger,
        ApplicationDbContext context,
        IProductService productService,
        ICategoryService categoryService) : base(logger, context)
    {
        _productService = productService;
        _categoryService = categoryService;
    }

    // GET: /filtre/urunler
    [HttpGet]
    public async Task<IActionResult> Products(ProductFilterModel filter)
    {
        // Varsayılan değerler
        filter.Page ??= 1;
        filter.PageSize ??= 12;
        filter.SortBy ??= "name";

        var result = await _productService.GetFilteredProductsAsync(filter);
        
        // Filtre seçenekleri
        ViewData["Categories"] = await _categoryService.GetCategoriesForDropdownAsync();
        ViewData["Brands"] = await _productService.GetBrandsForDropdownAsync();
        ViewData["PriceRanges"] = GetPriceRanges();
        
        // Mevcut filtreyi sakla
        ViewData["CurrentFilter"] = filter;

        return View(result);
    }

    // POST: /filtre/urunler (Form gönderimi)
    [HttpPost]
    public IActionResult ProductsPost(ProductFilterModel filter)
    {
        // Query string oluştur
        var queryParams = new List<string>();
        
        if (!string.IsNullOrEmpty(filter.SearchTerm))
            queryParams.Add($"searchTerm={Uri.EscapeDataString(filter.SearchTerm)}");
        
        if (filter.CategoryId.HasValue)
            queryParams.Add($"categoryId={filter.CategoryId}");
        
        if (filter.BrandId.HasValue)
            queryParams.Add($"brandId={filter.BrandId}");
        
        if (filter.MinPrice.HasValue)
            queryParams.Add($"minPrice={filter.MinPrice}");
        
        if (filter.MaxPrice.HasValue)
            queryParams.Add($"maxPrice={filter.MaxPrice}");
        
        if (filter.InStock.HasValue)
            queryParams.Add($"inStock={filter.InStock}");
        
        if (!string.IsNullOrEmpty(filter.SortBy))
            queryParams.Add($"sortBy={filter.SortBy}");
        
        queryParams.Add($"page={filter.Page ?? 1}");

        var queryString = string.Join("&", queryParams);
        return RedirectToAction("Products", new { queryString = queryString });
    }

    // AJAX Filtreleme
    [HttpPost]
    public async Task<IActionResult> FilterProducts([FromBody] ProductFilterModel filter)
    {
        filter.Page ??= 1;
        filter.PageSize ??= 12;

        var result = await _productService.GetFilteredProductsAsync(filter);
        
        return Json(new
        {
            success = true,
            products = result.Items,
            totalCount = result.TotalCount,
            totalPages = result.TotalPages,
            currentPage = result.Page
        });
    }

    private List<SelectListItem> GetPriceRanges()
    {
        return new List<SelectListItem>
        {
            new SelectListItem { Value = "0-50", Text = "0-50 TL" },
            new SelectListItem { Value = "50-100", Text = "50-100 TL" },
            new SelectListItem { Value = "100-200", Text = "100-200 TL" },
            new SelectListItem { Value = "200-500", Text = "200-500 TL" },
            new SelectListItem { Value = "500-1000", Text = "500-1000 TL" },
            new SelectListItem { Value = "1000-0", Text = "1000 TL ve üzeri" }
        };
    }
}
```

## 🚫 N+1 Problem Çözümleri

### Optimize Edilmiş Controller
```csharp
public class OptimizedProductController : BaseController
{
    private readonly IOptimizedProductService _productService;
    private readonly IBatchQueryService _batchQueryService;

    public OptimizedProductController(
        ILogger<OptimizedProductController> logger,
        ApplicationDbContext context,
        IOptimizedProductService productService,
        IBatchQueryService batchQueryService) : base(logger, context)
    {
        _productService = productService;
        _batchQueryService = batchQueryService;
    }

    // N+1 Önleyen Ürün Listesi
    public async Task<IActionResult> OptimizedList(int page = 1)
    {
        var products = await _productService.GetProductsWithIncludesAsync(page, 12);
        
        // Batch query ile ekstra verileri al
        var productIds = products.Items.Select(p => p.Id).ToList();
        var imagesTask = _batchQueryService.GetProductImagesAsync(productIds);
        var reviewCountsTask = _batchQueryService.GetProductReviewCountsAsync(productIds);
        
        await Task.WhenAll(imagesTask, reviewCountsTask);
        
        var images = await imagesTask;
        var reviewCounts = await reviewCountsTask;
        
        // ViewModel oluştur
        var viewModel = new ProductListViewModel
        {
            Products = products.Items,
            Images = images,
            ReviewCounts = reviewCounts,
            Pagination = products
        };
        
        return View(viewModel);
    }

    // Eager Loading ile Detay Sayfası
    public async Task<IActionResult> OptimizedDetails(int id)
    {
        var product = await _productService.GetProductWithAllRelationsAsync(id);
        if (product == null)
        {
            AddErrorMessage("Ürün bulunamadı.");
            return RedirectToAction(nameof(OptimizedList));
        }

        // İlişkili ürünleri al (N+1 önleme)
        var relatedProducts = await _productService.GetRelatedProductsAsync(id, 4);
        
        var viewModel = new ProductDetailViewModel
        {
            Product = product,
            RelatedProducts = relatedProducts
        };
        
        return View(viewModel);
    }
}
```

## 📤 File Upload İşlemleri

### File Upload Controller
```csharp
[Authorize]
public class FileUploadController : BaseController
{
    private readonly IFileService _fileService;
    private readonly IWebHostEnvironment _environment;

    public FileUploadController(
        ILogger<FileUploadController> logger,
        ApplicationDbContext context,
        IFileService fileService,
        IWebHostEnvironment environment) : base(logger, context)
    {
        _fileService = fileService;
        _environment = environment;
    }

    // GET: /dosya/yukle
    public IActionResult Upload()
    {
        return View();
    }

    // POST: /dosya/yukle
    [HttpPost]
    [ValidateAntiForgeryToken]
    public async Task<IActionResult> Upload(FileUploadViewModel model)
    {
        if (!ModelState.IsValid)
        {
            AddModelErrors();
            return View(model);
        }

        try
        {
            var allowedExtensions = new[] { ".jpg", ".jpeg", ".png", ".gif", ".pdf", ".doc", ".docx" };
            var maxFileSize = 5 * 1024 * 1024; // 5MB

            var result = await _fileService.ValidateAndSaveFileAsync(
                model.File, 
                "uploads", 
                allowedExtensions, 
                maxFileSize);

            if (!result.Success)
            {
                AddErrorMessage(result.Message);
                return View(model);
            }

            // Dosya bilgilerini veritabanına kaydet
            var fileRecord = new UploadedFile
            {
                FileName = result.FileName,
                OriginalFileName = model.File.FileName,
                FilePath = result.FilePath,
                FileSize = model.File.Length,
                ContentType = model.File.ContentType,
                UploadedById = User.FindFirstValue(ClaimTypes.NameIdentifier),
                UploadedAt = DateTime.Now
            };

            _context.UploadedFiles.Add(fileRecord);
            await _context.SaveChangesAsync();

            AddSuccessMessage("Dosya başarıyla yüklendi.");
            return RedirectToAction(nameof(UploadResults), new { id = fileRecord.Id });
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Dosya yükleme sırasında hata oluştu");
            AddErrorMessage("Dosya yüklenirken bir hata oluştu.");
            return View(model);
        }
    }

    // Çoklu Dosya Yükleme
    [HttpPost]
    [ValidateAntiForgeryToken]
    public async Task<IActionResult> MultipleUpload(MultipleFileUploadViewModel model)
    {
        if (!ModelState.IsValid)
        {
            AddModelErrors();
            return View(model);
        }

        var results = new List<FileUploadResult>();
        
        foreach (var file in model.Files)
        {
            if (file.Length > 0)
            {
                var result = await _fileService.ValidateAndSaveFileAsync(
                    file, "uploads", new[] { ".jpg", ".jpeg", ".png" }, 2 * 1024 * 1024);

                results.Add(result);
            }
        }

        ViewBag.UploadResults = results;
        return View("UploadResults");
    }

    // Dosya İndirme
    public async Task<IActionResult> Download(int id)
    {
        var fileRecord = await _context.UploadedFiles.FindAsync(id);
        if (fileRecord == null)
        {
            AddErrorMessage("Dosya bulunamadı.");
            return RedirectToAction(nameof(Upload));
        }

        var filePath = Path.Combine(_environment.WebRootPath, fileRecord.FilePath);
        if (!System.IO.File.Exists(filePath))
        {
            AddErrorMessage("Dosya bulunamadı.");
            return RedirectToAction(nameof(Upload));
        }

        var fileBytes = await System.IO.File.ReadAllBytesAsync(filePath);
        return File(fileBytes, fileRecord.ContentType, fileRecord.OriginalFileName);
    }

    // GET: /dosya/sonuc/5
    public async Task<IActionResult> UploadResults(int id)
    {
        var fileRecord = await _context.UploadedFiles
            .Include(f => f.UploadedBy)
            .FirstOrDefaultAsync(f => f.Id == id);

        if (fileRecord == null)
        {
            AddErrorMessage("Dosya bulunamadı.");
            return RedirectToAction(nameof(Upload));
        }

        return View(fileRecord);
    }
}
```

## 🎯 Select List Dinamik Yükleme

### Dinamik Dropdown Controller
```csharp
public class DynamicDropdownController : BaseController
{
    private readonly ILocationService _locationService;
    private readonly ICategoryService _categoryService;

    public DynamicDropdownController(
        ILogger<DynamicDropdownController> logger,
        ApplicationDbContext context,
        ILocationService locationService,
        ICategoryService categoryService) : base(logger, context)
    {
        _locationService = locationService;
        _categoryService = categoryService;
    }

    // GET: /dynamic/address-form
    public async Task<IActionResult> AddressForm()
    {
        var viewModel = new AddressViewModel
        {
            Cities = await _locationService.GetCitiesAsync()
        };

        return View(viewModel);
    }

    // AJAX: İllere göre ilçeleri getir
    [HttpPost]
    public async Task<IActionResult> GetDistricts(int cityId)
    {
        var districts = await _locationService.GetDistrictsByCityIdAsync(cityId);
        return Json(districts);
    }

    // AJAX: Kategorilere göre alt kategorileri getir
    [HttpPost]
    public async Task<IActionResult> GetSubCategories(int categoryId)
    {
        var subCategories = await _categoryService.GetSubCategoriesAsync(categoryId);
        return Json(subCategories);
    }

    // AJAX: Markaya göre modelleri getir
    [HttpPost]
    public async Task<IActionResult> GetBrandModels(int brandId)
    {
        var models = await _productService.GetModelsByBrandIdAsync(brandId);
        return Json(models);
    }

    // Çok Seviyeli Dropdown Örneği
    public async Task<IActionResult> MultiLevelForm()
    {
        var viewModel = new MultiLevelFormViewModel
        {
            Countries = await _locationService.GetCountriesAsync()
        };

        return View(viewModel);
    }

    [HttpPost]
    public async Task<IActionResult> GetCities(int countryId)
    {
        var cities = await _locationService.GetCitiesByCountryIdAsync(countryId);
        return Json(cities);
    }

    [HttpPost]
    public async Task<IActionResult> GetDistrictsByCity(int cityId)
    {
        var districts = await _locationService.GetDistrictsByCityIdAsync(cityId);
        return Json(districts);
    }
}
```

## 🔧 Custom Model Binding

### Custom Model Binder Örnekleri
```csharp
// Price için custom model binder
public class PriceModelBinder : IModelBinder
{
    public Task BindModelAsync(ModelBindingContext bindingContext)
    {
        if (bindingContext == null)
        {
            throw new ArgumentNullException(nameof(bindingContext));
        }

        var modelName = bindingContext.ModelName;
        var valueProviderResult = bindingContext.ValueProvider.GetValue(modelName);

        if (valueProviderResult == ValueProviderResult.None)
        {
            return Task.CompletedTask;
        }

        bindingContext.ModelState.SetModelValue(modelName, valueProviderResult);

        var value = valueProviderResult.FirstValue;

        if (string.IsNullOrEmpty(value))
        {
            return Task.CompletedTask;
        }

        // TL işaretini ve noktaları temizle
        value = value.Replace("₺", "").Replace("TL", "").Replace(".", "").Replace(",", ".").Trim();

        if (!decimal.TryParse(value, NumberStyles.Any, CultureInfo.InvariantCulture, out var price))
        {
            bindingContext.ModelState.TryAddModelError(modelName, "Geçersiz fiyat formatı.");
            return Task.CompletedTask;
        }

        bindingContext.Result = ModelBindingResult.Success(price);
        return Task.CompletedTask;
    }
}

// Custom model binder kullanımı
[ModelBinder(BinderType = typeof(PriceModelBinder))]
public class Price
{
    public decimal Value { get; set; }
    
    public Price(decimal value)
    {
        Value = value;
    }
    
    public override string ToString()
    {
        return Value.ToString("C", new CultureInfo("tr-TR"));
    }
}

// Complex type için custom binder
public class ProductFilterModelBinder : IModelBinder
{
    public Task BindModelAsync(ModelBindingContext bindingContext)
    {
        var model = new ProductFilterModel();
        
        // Query string'den değerleri oku
        var request = bindingContext.HttpContext.Request;
        
        model.SearchTerm = request.Query["searchTerm"].ToString();
        model.CategoryId = int.TryParse(request.Query["categoryId"], out var catId) ? catId : null;
        model.BrandId = int.TryParse(request.Query["brandId"], out var brandId) ? brandId : null;
        model.MinPrice = decimal.TryParse(request.Query["minPrice"], out var minPrice) ? minPrice : null;
        model.MaxPrice = decimal.TryParse(request.Query["maxPrice"], out var maxPrice) ? maxPrice : null;
        model.Page = int.TryParse(request.Query["page"], out var page) ? page : 1;
        model.SortBy = request.Query["sortBy"].ToString();
        
        bindingContext.Result = ModelBindingResult.Success(model);
        return Task.CompletedTask;
    }
}
```

## 🛡️ Error Handling

### Global Error Handling Controller
```csharp
public class ErrorController : Controller
{
    private readonly ILogger<ErrorController> _logger;

    public ErrorController(ILogger<ErrorController> logger)
    {
        _logger = logger;
    }

    [Route("/hata")]
    [ResponseCache(Duration = 0, Location = ResponseCacheLocation.None, NoStore = true)]
    public IActionResult Index()
    {
        var exceptionHandlerPathFeature = HttpContext.Features.Get<IExceptionHandlerPathFeature>();
        
        if (exceptionHandlerPathFeature?.Error != null)
        {
            _logger.LogError(exceptionHandlerPathFeature.Error, 
                "Hata oluştu: {Path}", exceptionHandlerPathFeature.Path);
        }

        return View();
    }

    [Route("/hata/404")]
    public IActionResult NotFound404()
    {
        Response.StatusCode = 404;
        return View();
    }

    [Route("/hata/500")]
    public IActionResult InternalServerError()
    {
        Response.StatusCode = 500;
        return View();
    }

    [Route("/hata/403")]
    public IActionResult AccessDenied()
    {
        Response.StatusCode = 403;
        return View();
    }

    // AJAX istekleri için hata dönüşü
    [HttpPost]
    public IActionResult AjaxError(string message)
    {
        _logger.LogError("AJAX hatası: {Message}", message);
        
        return Json(new
        {
            success = false,
            message = "İşlem sırasında bir hata oluştu.",
            error = message
        });
    }
}
```

---

## 📚 ViewModel Örnekleri

```csharp
// Adres Formu ViewModel
public class AddressViewModel
{
    [Required(ErrorMessage = "Şehir seçimi zorunludur")]
    public int? CityId { get; set; }
    
    [Required(ErrorMessage = "İlçe seçimi zorunludur")]
    public int? DistrictId { get; set; }
    
    [Required(ErrorMessage = "Adres zorunludur")]
    [StringLength(500)]
    public string FullAddress { get; set; }
    
    [StringLength(10)]
    public string PostalCode { get; set; }
    
    public List<SelectListItem> Cities { get; set; } = new();
    public List<SelectListItem> Districts { get; set; } = new();
}

// Ürün Filtre Modeli
public class ProductFilterModel
{
    public string SearchTerm { get; set; }
    public int? CategoryId { get; set; }
    public int? BrandId { get; set; }
    public decimal? MinPrice { get; set; }
    public decimal? MaxPrice { get; set; }
    public bool? InStock { get; set; }
    public int? Page { get; set; }
    public int? PageSize { get; set; }
    public string SortBy { get; set; }
    public string SortDirection { get; set; }
}

// Dosya Yükleme ViewModel
public class FileUploadViewModel
{
    [Required(ErrorMessage = "Dosya seçimi zorunludur")]
    [DataType(DataType.Upload)]
    public IFormFile File { get; set; }
    
    [StringLength(200)]
    public string Description { get; set; }
}

public class MultipleFileUploadViewModel
{
    [Required(ErrorMessage = "En az bir dosya seçmelisiniz")]
    [MinLength(1, ErrorMessage = "En az bir dosya seçmelisiniz")]
    public List<IFormFile> Files { get; set; } = new();
}
```

---

## 🎯 Best Practices Özeti

1. **Separation of Concerns**: Business logic'i service katmanına taşı
2. **Model Validation**: DTO seviyesinde validation ekle
3. **Error Handling**: Global exception handler kullan
4. **N+1 Prevention**: Eager loading ve batch queries kullan
5. **Security**: Authorization, anti-forgery token kullan
6. **Performance**: Pagination, caching implemente et
7. **Maintainability**: Base controller, generic repository kullan
8. **User Experience**: TempData mesajları, partial view'ler kullan

---

**⭐ Bu rehber faydalı olduysa yıldız vermeyi unutmayın!**
