USE [master]
GO
/****** Object:  Database [Sona]    Script Date: 18-Jun-24 18:34:04 ******/
CREATE DATABASE [Sona]
 CONTAINMENT = NONE
 ON  PRIMARY 
( NAME = N'Sona', FILENAME = N'C:\Program Files\Microsoft SQL Server\MSSQL15.SQLEXPRESS\MSSQL\DATA\Sona.mdf' , SIZE = 8192KB , MAXSIZE = UNLIMITED, FILEGROWTH = 65536KB )
 LOG ON 
( NAME = N'Sona_log', FILENAME = N'C:\Program Files\Microsoft SQL Server\MSSQL15.SQLEXPRESS\MSSQL\DATA\Sona_log.ldf' , SIZE = 8192KB , MAXSIZE = 2048GB , FILEGROWTH = 65536KB )
 WITH CATALOG_COLLATION = DATABASE_DEFAULT
GO
ALTER DATABASE [Sona] SET COMPATIBILITY_LEVEL = 150
GO
IF (1 = FULLTEXTSERVICEPROPERTY('IsFullTextInstalled'))
begin
EXEC [Sona].[dbo].[sp_fulltext_database] @action = 'enable'
end
GO
ALTER DATABASE [Sona] SET ANSI_NULL_DEFAULT OFF 
GO
ALTER DATABASE [Sona] SET ANSI_NULLS OFF 
GO
ALTER DATABASE [Sona] SET ANSI_PADDING OFF 
GO
ALTER DATABASE [Sona] SET ANSI_WARNINGS OFF 
GO
ALTER DATABASE [Sona] SET ARITHABORT OFF 
GO
ALTER DATABASE [Sona] SET AUTO_CLOSE OFF 
GO
ALTER DATABASE [Sona] SET AUTO_SHRINK OFF 
GO
ALTER DATABASE [Sona] SET AUTO_UPDATE_STATISTICS ON 
GO
ALTER DATABASE [Sona] SET CURSOR_CLOSE_ON_COMMIT OFF 
GO
ALTER DATABASE [Sona] SET CURSOR_DEFAULT  GLOBAL 
GO
ALTER DATABASE [Sona] SET CONCAT_NULL_YIELDS_NULL OFF 
GO
ALTER DATABASE [Sona] SET NUMERIC_ROUNDABORT OFF 
GO
ALTER DATABASE [Sona] SET QUOTED_IDENTIFIER OFF 
GO
ALTER DATABASE [Sona] SET RECURSIVE_TRIGGERS OFF 
GO
ALTER DATABASE [Sona] SET  DISABLE_BROKER 
GO
ALTER DATABASE [Sona] SET AUTO_UPDATE_STATISTICS_ASYNC OFF 
GO
ALTER DATABASE [Sona] SET DATE_CORRELATION_OPTIMIZATION OFF 
GO
ALTER DATABASE [Sona] SET TRUSTWORTHY OFF 
GO
ALTER DATABASE [Sona] SET ALLOW_SNAPSHOT_ISOLATION OFF 
GO
ALTER DATABASE [Sona] SET PARAMETERIZATION SIMPLE 
GO
ALTER DATABASE [Sona] SET READ_COMMITTED_SNAPSHOT OFF 
GO
ALTER DATABASE [Sona] SET HONOR_BROKER_PRIORITY OFF 
GO
ALTER DATABASE [Sona] SET RECOVERY SIMPLE 
GO
ALTER DATABASE [Sona] SET  MULTI_USER 
GO
ALTER DATABASE [Sona] SET PAGE_VERIFY CHECKSUM  
GO
ALTER DATABASE [Sona] SET DB_CHAINING OFF 
GO
ALTER DATABASE [Sona] SET FILESTREAM( NON_TRANSACTED_ACCESS = OFF ) 
GO
ALTER DATABASE [Sona] SET TARGET_RECOVERY_TIME = 60 SECONDS 
GO
ALTER DATABASE [Sona] SET DELAYED_DURABILITY = DISABLED 
GO
ALTER DATABASE [Sona] SET ACCELERATED_DATABASE_RECOVERY = OFF  
GO
ALTER DATABASE [Sona] SET QUERY_STORE = OFF
GO
USE [Sona]
GO
/****** Object:  Table [dbo].[__EFMigrationsHistory]    Script Date: 18-Jun-24 18:34:04 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[__EFMigrationsHistory](
	[MigrationId] [nvarchar](150) NOT NULL,
	[ProductVersion] [nvarchar](32) NOT NULL,
 CONSTRAINT [PK___EFMigrationsHistory] PRIMARY KEY CLUSTERED 
(
	[MigrationId] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY]
GO
/****** Object:  Table [dbo].[BookingRooms]    Script Date: 18-Jun-24 18:34:04 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[BookingRooms](
	[BookingId] [int] NOT NULL,
	[RoomId] [int] NOT NULL,
	[quantity] [int] NOT NULL,
 CONSTRAINT [PK_BookingRooms] PRIMARY KEY CLUSTERED 
(
	[RoomId] ASC,
	[BookingId] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY]
GO
/****** Object:  Table [dbo].[Bookings]    Script Date: 18-Jun-24 18:34:04 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[Bookings](
	[Id] [int] IDENTITY(1,1) NOT NULL,
	[UserId] [int] NOT NULL,
	[TravelingForWork] [bit] NOT NULL,
	[NumberOfAdults] [int] NOT NULL,
	[NumberOfChildren] [int] NOT NULL,
	[GestName] [nvarchar](60) NOT NULL,
	[Request] [nvarchar](200) NULL,
	[RestaurantServiceId] [int] NULL,
	[CheckIn] [datetime2](7) NOT NULL,
	[CheckOut] [datetime2](7) NOT NULL,
	[FinalPrice] [decimal](18, 2) NOT NULL,
	[CreatedAt] [datetime2](7) NOT NULL,
	[UpdatedAt] [datetime2](7) NULL,
	[IsActive] [bit] NOT NULL,
 CONSTRAINT [PK_Bookings] PRIMARY KEY CLUSTERED 
(
	[Id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY]
GO
/****** Object:  Table [dbo].[ErrorLogs]    Script Date: 18-Jun-24 18:34:04 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[ErrorLogs](
	[ErrorId] [uniqueidentifier] NOT NULL,
	[Message] [nvarchar](max) NOT NULL,
	[StrackTrace] [nvarchar](max) NOT NULL,
	[Time] [datetime2](7) NOT NULL,
 CONSTRAINT [PK_ErrorLogs] PRIMARY KEY CLUSTERED 
(
	[ErrorId] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY] TEXTIMAGE_ON [PRIMARY]
GO
/****** Object:  Table [dbo].[RestaurantServices]    Script Date: 18-Jun-24 18:34:04 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[RestaurantServices](
	[Id] [int] IDENTITY(1,1) NOT NULL,
	[Name] [nvarchar](60) NOT NULL,
	[Description] [nvarchar](150) NOT NULL,
	[PricePerDay] [decimal](18, 2) NOT NULL,
	[CreatedAt] [datetime2](7) NOT NULL,
	[UpdatedAt] [datetime2](7) NULL,
	[IsActive] [bit] NOT NULL,
 CONSTRAINT [PK_RestaurantServices] PRIMARY KEY CLUSTERED 
(
	[Id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY]
GO
/****** Object:  Table [dbo].[Reviews]    Script Date: 18-Jun-24 18:34:04 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[Reviews](
	[Id] [int] IDENTITY(1,1) NOT NULL,
	[Rate] [int] NOT NULL,
	[Comment] [nvarchar](250) NOT NULL,
	[UserId] [int] NOT NULL,
	[RoomId] [int] NOT NULL,
	[CreatedAt] [datetime2](7) NOT NULL,
	[UpdatedAt] [datetime2](7) NULL,
	[IsActive] [bit] NOT NULL,
 CONSTRAINT [PK_Reviews] PRIMARY KEY CLUSTERED 
(
	[Id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY]
GO
/****** Object:  Table [dbo].[RoomImages]    Script Date: 18-Jun-24 18:34:04 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[RoomImages](
	[Id] [int] IDENTITY(1,1) NOT NULL,
	[RoomId] [int] NOT NULL,
	[ImagePath] [nvarchar](150) NOT NULL,
 CONSTRAINT [PK_RoomImages] PRIMARY KEY CLUSTERED 
(
	[Id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY]
GO
/****** Object:  Table [dbo].[Rooms]    Script Date: 18-Jun-24 18:34:04 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[Rooms](
	[Id] [int] IDENTITY(1,1) NOT NULL,
	[Name] [nvarchar](max) NULL,
	[Capacity] [int] NOT NULL,
	[Size] [int] NOT NULL,
	[NumberOfUnits] [int] NOT NULL,
	[Price] [decimal](18, 2) NOT NULL,
	[CreatedAt] [datetime2](7) NOT NULL,
	[UpdatedAt] [datetime2](7) NULL,
	[IsActive] [bit] NOT NULL,
 CONSTRAINT [PK_Rooms] PRIMARY KEY CLUSTERED 
(
	[Id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY] TEXTIMAGE_ON [PRIMARY]
GO
/****** Object:  Table [dbo].[RoomServices]    Script Date: 18-Jun-24 18:34:04 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[RoomServices](
	[RoomId] [int] NOT NULL,
	[ServiceId] [int] NOT NULL,
 CONSTRAINT [PK_RoomServices] PRIMARY KEY CLUSTERED 
(
	[RoomId] ASC,
	[ServiceId] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY]
GO
/****** Object:  Table [dbo].[Services]    Script Date: 18-Jun-24 18:34:04 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[Services](
	[Id] [int] IDENTITY(1,1) NOT NULL,
	[Name] [nvarchar](70) NOT NULL,
	[CreatedAt] [datetime2](7) NOT NULL,
	[IsActive] [bit] NOT NULL,
	[UpdatedAt] [datetime2](7) NULL,
 CONSTRAINT [PK_Services] PRIMARY KEY CLUSTERED 
(
	[Id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY]
GO
/****** Object:  Table [dbo].[UseCaseLogs]    Script Date: 18-Jun-24 18:34:04 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[UseCaseLogs](
	[Id] [int] IDENTITY(1,1) NOT NULL,
	[UseCaseName] [nvarchar](50) NOT NULL,
	[Username] [nvarchar](20) NOT NULL,
	[UseCaseData] [nvarchar](max) NULL,
	[ExecutedAt] [datetime2](7) NOT NULL,
 CONSTRAINT [PK_UseCaseLogs] PRIMARY KEY CLUSTERED 
(
	[Id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY] TEXTIMAGE_ON [PRIMARY]
GO
/****** Object:  Table [dbo].[Users]    Script Date: 18-Jun-24 18:34:04 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[Users](
	[Id] [int] IDENTITY(1,1) NOT NULL,
	[Email] [nvarchar](60) NOT NULL,
	[Username] [nvarchar](20) NOT NULL,
	[FirstName] [nvarchar](20) NULL,
	[LastName] [nvarchar](50) NULL,
	[Password] [nvarchar](120) NOT NULL,
	[CreatedAt] [datetime2](7) NOT NULL,
	[UpdatedAt] [datetime2](7) NULL,
	[IsActive] [bit] NOT NULL,
 CONSTRAINT [PK_Users] PRIMARY KEY CLUSTERED 
(
	[Id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY]
GO
/****** Object:  Table [dbo].[UserUseCase]    Script Date: 18-Jun-24 18:34:04 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[UserUseCase](
	[UserId] [int] NOT NULL,
	[UseCaseId] [int] NOT NULL,
 CONSTRAINT [PK_UserUseCase] PRIMARY KEY CLUSTERED 
(
	[UserId] ASC,
	[UseCaseId] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY]
GO
INSERT [dbo].[__EFMigrationsHistory] ([MigrationId], [ProductVersion]) VALUES (N'20240605130528_rooms_table', N'8.0.6')
INSERT [dbo].[__EFMigrationsHistory] ([MigrationId], [ProductVersion]) VALUES (N'20240605131816_services_table', N'8.0.6')
INSERT [dbo].[__EFMigrationsHistory] ([MigrationId], [ProductVersion]) VALUES (N'20240605132821_room_services_table', N'8.0.6')
INSERT [dbo].[__EFMigrationsHistory] ([MigrationId], [ProductVersion]) VALUES (N'20240605133715_room_images_table', N'8.0.6')
INSERT [dbo].[__EFMigrationsHistory] ([MigrationId], [ProductVersion]) VALUES (N'20240605134814_users_table', N'8.0.6')
INSERT [dbo].[__EFMigrationsHistory] ([MigrationId], [ProductVersion]) VALUES (N'20240605135422_RestaurantService_table', N'8.0.6')
INSERT [dbo].[__EFMigrationsHistory] ([MigrationId], [ProductVersion]) VALUES (N'20240605140452_Reviews_table', N'8.0.6')
INSERT [dbo].[__EFMigrationsHistory] ([MigrationId], [ProductVersion]) VALUES (N'20240605142217_Bookings_table', N'8.0.6')
INSERT [dbo].[__EFMigrationsHistory] ([MigrationId], [ProductVersion]) VALUES (N'20240605143051_BookingRooms_table', N'8.0.6')
INSERT [dbo].[__EFMigrationsHistory] ([MigrationId], [ProductVersion]) VALUES (N'20240606075933_use-case-table', N'8.0.6')
INSERT [dbo].[__EFMigrationsHistory] ([MigrationId], [ProductVersion]) VALUES (N'20240606080219_error-log-table', N'8.0.6')
INSERT [dbo].[__EFMigrationsHistory] ([MigrationId], [ProductVersion]) VALUES (N'20240607155627_userUseCaseTabele', N'8.0.6')
INSERT [dbo].[__EFMigrationsHistory] ([MigrationId], [ProductVersion]) VALUES (N'20240611122512_executedAt', N'8.0.6')
INSERT [dbo].[__EFMigrationsHistory] ([MigrationId], [ProductVersion]) VALUES (N'20240616095725_roomService', N'8.0.6')
INSERT [dbo].[__EFMigrationsHistory] ([MigrationId], [ProductVersion]) VALUES (N'20240617095408_restaurantService-booking', N'8.0.6')
GO
INSERT [dbo].[BookingRooms] ([BookingId], [RoomId], [quantity]) VALUES (2, 2, 1)
INSERT [dbo].[BookingRooms] ([BookingId], [RoomId], [quantity]) VALUES (7, 2, 1)
INSERT [dbo].[BookingRooms] ([BookingId], [RoomId], [quantity]) VALUES (8, 2, 1)
INSERT [dbo].[BookingRooms] ([BookingId], [RoomId], [quantity]) VALUES (9, 2, 1)
INSERT [dbo].[BookingRooms] ([BookingId], [RoomId], [quantity]) VALUES (7, 3, 2)
INSERT [dbo].[BookingRooms] ([BookingId], [RoomId], [quantity]) VALUES (2, 4, 1)
INSERT [dbo].[BookingRooms] ([BookingId], [RoomId], [quantity]) VALUES (3, 21, 1)
GO
SET IDENTITY_INSERT [dbo].[Bookings] ON 

INSERT [dbo].[Bookings] ([Id], [UserId], [TravelingForWork], [NumberOfAdults], [NumberOfChildren], [GestName], [Request], [RestaurantServiceId], [CheckIn], [CheckOut], [FinalPrice], [CreatedAt], [UpdatedAt], [IsActive]) VALUES (2, 1, 0, 1, 0, N'jelena berber', NULL, 1, CAST(N'2024-06-30T00:00:00.0000000' AS DateTime2), CAST(N'2024-07-06T00:00:00.0000000' AS DateTime2), CAST(444.00 AS Decimal(18, 2)), CAST(N'2024-06-17T11:44:51.2200000' AS DateTime2), CAST(N'2024-06-17T18:07:10.6197322' AS DateTime2), 0)
INSERT [dbo].[Bookings] ([Id], [UserId], [TravelingForWork], [NumberOfAdults], [NumberOfChildren], [GestName], [Request], [RestaurantServiceId], [CheckIn], [CheckOut], [FinalPrice], [CreatedAt], [UpdatedAt], [IsActive]) VALUES (3, 1, 1, 2, 1, N'jelena berber', NULL, NULL, CAST(N'2024-06-30T00:00:00.0000000' AS DateTime2), CAST(N'2024-07-06T00:00:00.0000000' AS DateTime2), CAST(234235.00 AS Decimal(18, 2)), CAST(N'2024-06-17T15:04:35.7066667' AS DateTime2), NULL, 1)
INSERT [dbo].[Bookings] ([Id], [UserId], [TravelingForWork], [NumberOfAdults], [NumberOfChildren], [GestName], [Request], [RestaurantServiceId], [CheckIn], [CheckOut], [FinalPrice], [CreatedAt], [UpdatedAt], [IsActive]) VALUES (6, 1, 0, 1, 0, N'jelena berber', NULL, 1, CAST(N'2024-06-30T00:00:00.0000000' AS DateTime2), CAST(N'2024-07-06T00:00:00.0000000' AS DateTime2), CAST(444.00 AS Decimal(18, 2)), CAST(N'2024-06-17T17:15:28.8091475' AS DateTime2), NULL, 1)
INSERT [dbo].[Bookings] ([Id], [UserId], [TravelingForWork], [NumberOfAdults], [NumberOfChildren], [GestName], [Request], [RestaurantServiceId], [CheckIn], [CheckOut], [FinalPrice], [CreatedAt], [UpdatedAt], [IsActive]) VALUES (7, 1, 0, 1, 0, N'jelena berber', NULL, 1, CAST(N'2024-06-30T00:00:00.0000000' AS DateTime2), CAST(N'2024-07-06T00:00:00.0000000' AS DateTime2), CAST(444.00 AS Decimal(18, 2)), CAST(N'2024-06-17T17:23:05.5510619' AS DateTime2), NULL, 1)
INSERT [dbo].[Bookings] ([Id], [UserId], [TravelingForWork], [NumberOfAdults], [NumberOfChildren], [GestName], [Request], [RestaurantServiceId], [CheckIn], [CheckOut], [FinalPrice], [CreatedAt], [UpdatedAt], [IsActive]) VALUES (8, 1, 0, 2, 0, N'jelena berber', N'', 1, CAST(N'2024-06-24T00:00:00.0000000' AS DateTime2), CAST(N'2024-07-24T00:00:00.0000000' AS DateTime2), CAST(34455.00 AS Decimal(18, 2)), CAST(N'2024-06-18T14:31:00.3890145' AS DateTime2), NULL, 1)
INSERT [dbo].[Bookings] ([Id], [UserId], [TravelingForWork], [NumberOfAdults], [NumberOfChildren], [GestName], [Request], [RestaurantServiceId], [CheckIn], [CheckOut], [FinalPrice], [CreatedAt], [UpdatedAt], [IsActive]) VALUES (9, 1, 0, 2, 0, N'jelena berber', N'', 2, CAST(N'2024-06-24T00:00:00.0000000' AS DateTime2), CAST(N'2024-07-24T00:00:00.0000000' AS DateTime2), CAST(34455.00 AS Decimal(18, 2)), CAST(N'2024-06-18T14:34:31.3783380' AS DateTime2), NULL, 1)
SET IDENTITY_INSERT [dbo].[Bookings] OFF
GO
SET IDENTITY_INSERT [dbo].[RestaurantServices] ON 

INSERT [dbo].[RestaurantServices] ([Id], [Name], [Description], [PricePerDay], [CreatedAt], [UpdatedAt], [IsActive]) VALUES (1, N'dorucak', N'ffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff', CAST(55.00 AS Decimal(18, 2)), CAST(N'2024-06-14T15:16:30.9422179' AS DateTime2), CAST(N'2024-06-14T17:54:03.5966255' AS DateTime2), 1)
INSERT [dbo].[RestaurantServices] ([Id], [Name], [Description], [PricePerDay], [CreatedAt], [UpdatedAt], [IsActive]) VALUES (2, N'rucak', N'sfhjehfe', CAST(33.00 AS Decimal(18, 2)), CAST(N'2024-06-18T16:34:00.3500000' AS DateTime2), NULL, 0)
SET IDENTITY_INSERT [dbo].[RestaurantServices] OFF
GO
SET IDENTITY_INSERT [dbo].[Reviews] ON 

INSERT [dbo].[Reviews] ([Id], [Rate], [Comment], [UserId], [RoomId], [CreatedAt], [UpdatedAt], [IsActive]) VALUES (1, 2, N'izmanjena recenzija', 1, 3, CAST(N'2024-06-17T18:53:46.6576651' AS DateTime2), CAST(N'2024-06-18T08:16:40.5383586' AS DateTime2), 0)
INSERT [dbo].[Reviews] ([Id], [Rate], [Comment], [UserId], [RoomId], [CreatedAt], [UpdatedAt], [IsActive]) VALUES (2, 3, N'sdvdfgfgfgfg', 3, 3, CAST(N'2024-06-18T10:21:32.6566667' AS DateTime2), NULL, 1)
SET IDENTITY_INSERT [dbo].[Reviews] OFF
GO
SET IDENTITY_INSERT [dbo].[RoomImages] ON 

INSERT [dbo].[RoomImages] ([Id], [RoomId], [ImagePath]) VALUES (1, 20, N'552c5bfc-63b9-46f1-beb9-91d86fe5a99b.png')
INSERT [dbo].[RoomImages] ([Id], [RoomId], [ImagePath]) VALUES (2, 22, N'image1.png')
INSERT [dbo].[RoomImages] ([Id], [RoomId], [ImagePath]) VALUES (3, 23, N'image1.png')
INSERT [dbo].[RoomImages] ([Id], [RoomId], [ImagePath]) VALUES (4, 24, N'image1.png')
INSERT [dbo].[RoomImages] ([Id], [RoomId], [ImagePath]) VALUES (5, 25, N'image1.png')
SET IDENTITY_INSERT [dbo].[RoomImages] OFF
GO
SET IDENTITY_INSERT [dbo].[Rooms] ON 

INSERT [dbo].[Rooms] ([Id], [Name], [Capacity], [Size], [NumberOfUnits], [Price], [CreatedAt], [UpdatedAt], [IsActive]) VALUES (1, N'sobica', 5, 55, 5, CAST(10.00 AS Decimal(18, 2)), CAST(N'2024-06-07T14:54:14.1905189' AS DateTime2), CAST(N'2024-06-14T14:34:27.3730232' AS DateTime2), 0)
INSERT [dbo].[Rooms] ([Id], [Name], [Capacity], [Size], [NumberOfUnits], [Price], [CreatedAt], [UpdatedAt], [IsActive]) VALUES (2, N'Druga soba', 2, 10, 5, CAST(5000.00 AS Decimal(18, 2)), CAST(N'2024-06-07T14:56:37.8973173' AS DateTime2), NULL, 1)
INSERT [dbo].[Rooms] ([Id], [Name], [Capacity], [Size], [NumberOfUnits], [Price], [CreatedAt], [UpdatedAt], [IsActive]) VALUES (3, N'treca soba', 2, 10, 5, CAST(5000.00 AS Decimal(18, 2)), CAST(N'2024-06-07T15:35:59.3549544' AS DateTime2), NULL, 1)
INSERT [dbo].[Rooms] ([Id], [Name], [Capacity], [Size], [NumberOfUnits], [Price], [CreatedAt], [UpdatedAt], [IsActive]) VALUES (4, N'cetvrta soba', 2, 10, 5, CAST(5000.00 AS Decimal(18, 2)), CAST(N'2024-06-07T15:39:28.4186912' AS DateTime2), NULL, 1)
INSERT [dbo].[Rooms] ([Id], [Name], [Capacity], [Size], [NumberOfUnits], [Price], [CreatedAt], [UpdatedAt], [IsActive]) VALUES (5, N'peta soba', 2, 10, 5, CAST(5000.00 AS Decimal(18, 2)), CAST(N'2024-06-07T15:42:32.7989520' AS DateTime2), NULL, 1)
INSERT [dbo].[Rooms] ([Id], [Name], [Capacity], [Size], [NumberOfUnits], [Price], [CreatedAt], [UpdatedAt], [IsActive]) VALUES (6, N'sesta soba', 2, 10, 5, CAST(5000.00 AS Decimal(18, 2)), CAST(N'2024-06-07T15:45:49.9787933' AS DateTime2), NULL, 1)
INSERT [dbo].[Rooms] ([Id], [Name], [Capacity], [Size], [NumberOfUnits], [Price], [CreatedAt], [UpdatedAt], [IsActive]) VALUES (7, N'sedma soba', 2, 10, 5, CAST(5000.00 AS Decimal(18, 2)), CAST(N'2024-06-07T15:47:01.6158029' AS DateTime2), NULL, 1)
INSERT [dbo].[Rooms] ([Id], [Name], [Capacity], [Size], [NumberOfUnits], [Price], [CreatedAt], [UpdatedAt], [IsActive]) VALUES (8, N'Osma soba', 2, 10, 5, CAST(5000.00 AS Decimal(18, 2)), CAST(N'2024-06-07T16:27:03.4383227' AS DateTime2), NULL, 1)
INSERT [dbo].[Rooms] ([Id], [Name], [Capacity], [Size], [NumberOfUnits], [Price], [CreatedAt], [UpdatedAt], [IsActive]) VALUES (9, N'Deveta soba', 2, 10, 5, CAST(5000.00 AS Decimal(18, 2)), CAST(N'2024-06-07T16:33:23.7842653' AS DateTime2), NULL, 1)
INSERT [dbo].[Rooms] ([Id], [Name], [Capacity], [Size], [NumberOfUnits], [Price], [CreatedAt], [UpdatedAt], [IsActive]) VALUES (10, N'Proba', 2, 10, 5, CAST(5000.00 AS Decimal(18, 2)), CAST(N'2024-06-07T16:37:53.5105785' AS DateTime2), NULL, 1)
INSERT [dbo].[Rooms] ([Id], [Name], [Capacity], [Size], [NumberOfUnits], [Price], [CreatedAt], [UpdatedAt], [IsActive]) VALUES (11, N'pkpk', 2, 10, 5, CAST(5000.00 AS Decimal(18, 2)), CAST(N'2024-06-07T16:40:25.7351741' AS DateTime2), NULL, 1)
INSERT [dbo].[Rooms] ([Id], [Name], [Capacity], [Size], [NumberOfUnits], [Price], [CreatedAt], [UpdatedAt], [IsActive]) VALUES (12, N'gdsdfg', 2, 10, 5, CAST(5000.00 AS Decimal(18, 2)), CAST(N'2024-06-07T16:43:23.1451896' AS DateTime2), NULL, 1)
INSERT [dbo].[Rooms] ([Id], [Name], [Capacity], [Size], [NumberOfUnits], [Price], [CreatedAt], [UpdatedAt], [IsActive]) VALUES (13, N'fiiinal', 2, 10, 5, CAST(5000.00 AS Decimal(18, 2)), CAST(N'2024-06-07T16:45:06.9894185' AS DateTime2), NULL, 1)
INSERT [dbo].[Rooms] ([Id], [Name], [Capacity], [Size], [NumberOfUnits], [Price], [CreatedAt], [UpdatedAt], [IsActive]) VALUES (14, N'fiiinal2', 2, 10, 5, CAST(5000.00 AS Decimal(18, 2)), CAST(N'2024-06-07T16:47:15.6748150' AS DateTime2), NULL, 1)
INSERT [dbo].[Rooms] ([Id], [Name], [Capacity], [Size], [NumberOfUnits], [Price], [CreatedAt], [UpdatedAt], [IsActive]) VALUES (15, N'fiiinal3', 2, 10, 5, CAST(5000.00 AS Decimal(18, 2)), CAST(N'2024-06-07T16:48:05.9637808' AS DateTime2), NULL, 1)
INSERT [dbo].[Rooms] ([Id], [Name], [Capacity], [Size], [NumberOfUnits], [Price], [CreatedAt], [UpdatedAt], [IsActive]) VALUES (16, N'fiiinal4', 2, 10, 5, CAST(5000.00 AS Decimal(18, 2)), CAST(N'2024-06-07T16:49:48.0744270' AS DateTime2), NULL, 1)
INSERT [dbo].[Rooms] ([Id], [Name], [Capacity], [Size], [NumberOfUnits], [Price], [CreatedAt], [UpdatedAt], [IsActive]) VALUES (17, N'fiiinal5', 2, 10, 5, CAST(5000.00 AS Decimal(18, 2)), CAST(N'2024-06-07T16:51:33.9377681' AS DateTime2), NULL, 1)
INSERT [dbo].[Rooms] ([Id], [Name], [Capacity], [Size], [NumberOfUnits], [Price], [CreatedAt], [UpdatedAt], [IsActive]) VALUES (18, N'fiiinal6', 2, 10, 5, CAST(5000.00 AS Decimal(18, 2)), CAST(N'2024-06-07T16:52:52.9164098' AS DateTime2), NULL, 1)
INSERT [dbo].[Rooms] ([Id], [Name], [Capacity], [Size], [NumberOfUnits], [Price], [CreatedAt], [UpdatedAt], [IsActive]) VALUES (19, N'fiiinal9', 2, 10, 5, CAST(5000.00 AS Decimal(18, 2)), CAST(N'2024-06-11T12:15:26.1575704' AS DateTime2), NULL, 1)
INSERT [dbo].[Rooms] ([Id], [Name], [Capacity], [Size], [NumberOfUnits], [Price], [CreatedAt], [UpdatedAt], [IsActive]) VALUES (20, N'fii', 2, 10, 5, CAST(5000.00 AS Decimal(18, 2)), CAST(N'2024-06-12T12:33:07.7188302' AS DateTime2), NULL, 1)
INSERT [dbo].[Rooms] ([Id], [Name], [Capacity], [Size], [NumberOfUnits], [Price], [CreatedAt], [UpdatedAt], [IsActive]) VALUES (21, N'trokrevetna soba', 3, 40, 1, CAST(2222.00 AS Decimal(18, 2)), CAST(N'2024-06-17T15:03:10.9266667' AS DateTime2), NULL, 1)
INSERT [dbo].[Rooms] ([Id], [Name], [Capacity], [Size], [NumberOfUnits], [Price], [CreatedAt], [UpdatedAt], [IsActive]) VALUES (22, N'Proba soba', 2, 40, 3, CAST(333.00 AS Decimal(18, 2)), CAST(N'2024-06-18T14:48:51.9485449' AS DateTime2), NULL, 1)
INSERT [dbo].[Rooms] ([Id], [Name], [Capacity], [Size], [NumberOfUnits], [Price], [CreatedAt], [UpdatedAt], [IsActive]) VALUES (23, N'ddd soba', 2, 40, 3, CAST(333.00 AS Decimal(18, 2)), CAST(N'2024-06-18T14:49:57.5492734' AS DateTime2), NULL, 1)
INSERT [dbo].[Rooms] ([Id], [Name], [Capacity], [Size], [NumberOfUnits], [Price], [CreatedAt], [UpdatedAt], [IsActive]) VALUES (24, N'ered soba', 2, 40, 5, CAST(333.00 AS Decimal(18, 2)), CAST(N'2024-06-18T14:50:36.4958902' AS DateTime2), NULL, 1)
INSERT [dbo].[Rooms] ([Id], [Name], [Capacity], [Size], [NumberOfUnits], [Price], [CreatedAt], [UpdatedAt], [IsActive]) VALUES (25, N' soba', 2, 40, 5, CAST(333.00 AS Decimal(18, 2)), CAST(N'2024-06-18T14:51:02.6542365' AS DateTime2), NULL, 1)
SET IDENTITY_INSERT [dbo].[Rooms] OFF
GO
INSERT [dbo].[RoomServices] ([RoomId], [ServiceId]) VALUES (1, 2)
INSERT [dbo].[RoomServices] ([RoomId], [ServiceId]) VALUES (2, 5)
INSERT [dbo].[RoomServices] ([RoomId], [ServiceId]) VALUES (3, 5)
INSERT [dbo].[RoomServices] ([RoomId], [ServiceId]) VALUES (20, 5)
INSERT [dbo].[RoomServices] ([RoomId], [ServiceId]) VALUES (25, 5)
GO
SET IDENTITY_INSERT [dbo].[Services] ON 

INSERT [dbo].[Services] ([Id], [Name], [CreatedAt], [IsActive], [UpdatedAt]) VALUES (2, N'fen', CAST(N'0001-01-01T00:00:00.0000000' AS DateTime2), 0, NULL)
INSERT [dbo].[Services] ([Id], [Name], [CreatedAt], [IsActive], [UpdatedAt]) VALUES (3, N'peskiri', CAST(N'0001-01-01T00:00:00.0000000' AS DateTime2), 0, NULL)
INSERT [dbo].[Services] ([Id], [Name], [CreatedAt], [IsActive], [UpdatedAt]) VALUES (4, N'sampon', CAST(N'0001-01-01T00:00:00.0000000' AS DateTime2), 1, NULL)
INSERT [dbo].[Services] ([Id], [Name], [CreatedAt], [IsActive], [UpdatedAt]) VALUES (5, N'Bazen', CAST(N'2024-06-16T10:03:04.1909986' AS DateTime2), 1, CAST(N'2024-06-16T10:03:47.5536093' AS DateTime2))
SET IDENTITY_INSERT [dbo].[Services] OFF
GO
SET IDENTITY_INSERT [dbo].[UseCaseLogs] ON 

INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (1, N'UserRegistration', N'unauthorized', N'{"Email":"","Username":"","FirstName":"","LastName":"","Password":""}', CAST(N'0001-01-01T00:00:00.0000000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (2, N'UserRegistration', N'unauthorized', N'{"Email":"jelena.berber@gmail.com","Username":"","FirstName":"Jelena","LastName":"","Password":"lozinka123"}', CAST(N'0001-01-01T00:00:00.0000000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (3, N'UserRegistration', N'unauthorized', N'{"Email":"jelena.berber@gmail.com","Username":"jelenaberber","FirstName":"Jelena","LastName":"Berber","Password":"Lozinka123"}', CAST(N'0001-01-01T00:00:00.0000000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (4, N'EfCreateRoomCommand', N'unauthorized', N'{"Name":null,"Capacity":null,"Size":null,"NumberOfUnits":null,"Price":null,"Services":null,"Images":null}', CAST(N'0001-01-01T00:00:00.0000000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (5, N'EfCreateRoomCommand', N'unauthorized', N'{"Name":"","Capacity":-1,"Size":0,"NumberOfUnits":5,"Price":0.0,"Services":null,"Images":null}', CAST(N'0001-01-01T00:00:00.0000000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (6, N'EfCreateRoomCommand', N'unauthorized', N'{"Name":"Prva soba","Capacity":0,"Size":0,"NumberOfUnits":5,"Price":0.0,"Services":null,"Images":null}', CAST(N'0001-01-01T00:00:00.0000000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (7, N'EfCreateRoomCommand', N'unauthorized', N'{"Name":"Prva soba","Capacity":2,"Size":10,"NumberOfUnits":5,"Price":5000.0,"Services":null,"Images":null}', CAST(N'0001-01-01T00:00:00.0000000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (8, N'EfCreateRoomCommand', N'unauthorized', N'{"Name":"Prva soba","Capacity":2,"Size":10,"NumberOfUnits":5,"Price":5000.0,"Services":null,"Images":null}', CAST(N'0001-01-01T00:00:00.0000000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (9, N'EfCreateRoomCommand', N'unauthorized', N'{"Name":"Druga soba","Capacity":2,"Size":10,"NumberOfUnits":5,"Price":5000.0,"Services":null,"Images":null}', CAST(N'0001-01-01T00:00:00.0000000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (10, N'EfCreateRoomCommand', N'unauthorized', N'{"Name":"Druga soba","Capacity":2,"Size":10,"NumberOfUnits":5,"Price":5000.0,"Services":null,"Images":null}', CAST(N'0001-01-01T00:00:00.0000000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (11, N'EfCreateRoomCommand', N'unauthorized', N'{"Name":"treca soba","Capacity":2,"Size":10,"NumberOfUnits":5,"Price":5000.0,"Services":null,"Images":null}', CAST(N'0001-01-01T00:00:00.0000000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (12, N'EfCreateRoomCommand', N'unauthorized', N'{"Name":"treca soba","Capacity":2,"Size":10,"NumberOfUnits":5,"Price":5000.0,"Services":null,"Images":null}', CAST(N'0001-01-01T00:00:00.0000000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (13, N'EfCreateRoomCommand', N'unauthorized', N'{"Name":"cetvrta soba","Capacity":2,"Size":10,"NumberOfUnits":5,"Price":5000.0,"Services":null,"Images":null}', CAST(N'0001-01-01T00:00:00.0000000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (14, N'EfCreateRoomCommand', N'unauthorized', N'{"Name":"cetvrta soba","Capacity":2,"Size":10,"NumberOfUnits":5,"Price":5000.0,"Services":null,"Images":null}', CAST(N'0001-01-01T00:00:00.0000000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (15, N'EfCreateRoomCommand', N'unauthorized', N'{"Name":"peta soba","Capacity":2,"Size":10,"NumberOfUnits":5,"Price":5000.0,"Services":null,"Images":null}', CAST(N'0001-01-01T00:00:00.0000000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (16, N'EfCreateRoomCommand', N'unauthorized', N'{"Name":"peta soba","Capacity":2,"Size":10,"NumberOfUnits":5,"Price":5000.0,"Services":null,"Images":null}', CAST(N'0001-01-01T00:00:00.0000000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (17, N'EfCreateRoomCommand', N'unauthorized', N'{"Name":"sesta soba","Capacity":2,"Size":10,"NumberOfUnits":5,"Price":5000.0,"Services":null,"Images":null}', CAST(N'0001-01-01T00:00:00.0000000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (18, N'EfCreateRoomCommand', N'unauthorized', N'{"Name":"sesta soba","Capacity":2,"Size":10,"NumberOfUnits":5,"Price":5000.0,"Services":[1,2],"Images":null}', CAST(N'0001-01-01T00:00:00.0000000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (19, N'EfCreateRoomCommand', N'unauthorized', N'{"Name":"sedma soba","Capacity":2,"Size":10,"NumberOfUnits":5,"Price":5000.0,"Services":[1,2],"Images":null}', CAST(N'0001-01-01T00:00:00.0000000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (20, N'EfCreateRoomCommand', N'jelenaberber', N'{"Name":"Prva soba","Capacity":2,"Size":10,"NumberOfUnits":5,"Price":5000.0,"Services":[1,2],"Images":null}', CAST(N'0001-01-01T00:00:00.0000000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (21, N'EfCreateRoomCommand', N'jelenaberber', N'{"Name":"Osma soba","Capacity":2,"Size":10,"NumberOfUnits":5,"Price":5000.0,"Services":[1,2],"Images":null}', CAST(N'0001-01-01T00:00:00.0000000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (22, N'EfCreateRoomCommand', N'jelenaberber', N'{"Name":"Osma soba","Capacity":2,"Size":10,"NumberOfUnits":5,"Price":5000.0,"Services":[1,2],"Images":null}', CAST(N'0001-01-01T00:00:00.0000000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (23, N'EfCreateRoomCommand', N'jelenaberber', N'{"Name":"Deveta soba","Capacity":2,"Size":10,"NumberOfUnits":5,"Price":5000.0,"Services":[1,2],"Images":null}', CAST(N'0001-01-01T00:00:00.0000000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (24, N'EfCreateRoomCommand', N'jelenaberber', N'{"Name":"Proba","Capacity":2,"Size":10,"NumberOfUnits":5,"Price":5000.0,"Services":[1,2],"Images":null}', CAST(N'0001-01-01T00:00:00.0000000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (25, N'EfCreateRoomCommand', N'jelenaberber', N'{"Name":"pkpk","Capacity":2,"Size":10,"NumberOfUnits":5,"Price":5000.0,"Services":[1,2],"Images":null}', CAST(N'0001-01-01T00:00:00.0000000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (26, N'EfCreateRoomCommand', N'jelenaberber', N'{"Name":"pkpk","Capacity":2,"Size":10,"NumberOfUnits":5,"Price":5000.0,"Services":null,"Images":null}', CAST(N'0001-01-01T00:00:00.0000000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (27, N'EfCreateRoomCommand', N'jelenaberber', N'{"Name":"gdsdfg","Capacity":2,"Size":10,"NumberOfUnits":5,"Price":5000.0,"Services":null,"Images":null}', CAST(N'0001-01-01T00:00:00.0000000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (28, N'EfCreateRoomCommand', N'jelenaberber', N'{"Name":"fiiinal","Capacity":2,"Size":10,"NumberOfUnits":5,"Price":5000.0,"Services":null,"Images":null}', CAST(N'0001-01-01T00:00:00.0000000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (29, N'EfCreateRoomCommand', N'jelenaberber', N'{"Name":"fiiinal2","Capacity":2,"Size":10,"NumberOfUnits":5,"Price":5000.0,"Services":null,"Images":null}', CAST(N'0001-01-01T00:00:00.0000000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (30, N'EfCreateRoomCommand', N'jelenaberber', N'{"Name":"fiiinal3","Capacity":2,"Size":10,"NumberOfUnits":5,"Price":5000.0,"Services":null,"Images":null}', CAST(N'0001-01-01T00:00:00.0000000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (31, N'EfCreateRoomCommand', N'jelenaberber', N'{"Name":"fiiinal4","Capacity":2,"Size":10,"NumberOfUnits":5,"Price":5000.0,"Services":null,"Images":null}', CAST(N'0001-01-01T00:00:00.0000000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (32, N'EfCreateRoomCommand', N'jelenaberber', N'{"Name":"fiiinal5","Capacity":2,"Size":10,"NumberOfUnits":5,"Price":5000.0,"Services":null,"Images":null}', CAST(N'0001-01-01T00:00:00.0000000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (33, N'EfCreateRoomCommand', N'jelenaberber', N'{"Name":"fiiinal5","Capacity":2,"Size":10,"NumberOfUnits":5,"Price":5000.0,"Services":[1,2],"Images":null}', CAST(N'0001-01-01T00:00:00.0000000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (34, N'EfCreateRoomCommand', N'jelenaberber', N'{"Name":"fiiinal6","Capacity":2,"Size":10,"NumberOfUnits":5,"Price":5000.0,"Services":[1,2],"Images":null}', CAST(N'0001-01-01T00:00:00.0000000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (35, N'EfCreateRoomCommand', N'jelenaberber', N'{"Name":"fiiinal6","Capacity":2,"Size":10,"NumberOfUnits":5,"Price":5000.0,"Services":[1,2],"Images":null}', CAST(N'0001-01-01T00:00:00.0000000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (36, N'EfCreateRoomCommand', N'jelenaberber', N'{"Name":"fiiinal9","Capacity":2,"Size":10,"NumberOfUnits":5,"Price":5000.0,"Services":[1,2],"Images":null}', CAST(N'0001-01-01T00:00:00.0000000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (37, N'EfCreateRoomCommand', N'jelenaberber', N'{"Name":"fiiinal9","Capacity":2,"Size":10,"NumberOfUnits":5,"Price":5000.0,"Services":[1,2],"Images":null}', CAST(N'2024-06-11T14:25:44.9800000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (38, N'EfCreateRoomCommand', N'jelenaberber', N'{"Name":"fiiinal9","Capacity":2,"Size":10,"NumberOfUnits":5,"Price":5000.0,"Services":[1,2],"Images":["img.jpg"]}', CAST(N'2024-06-12T13:29:24.1366667' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (39, N'EfCreateRoomCommand', N'jelenaberber', N'{"Name":"fii","Capacity":2,"Size":10,"NumberOfUnits":5,"Price":5000.0,"Services":[1,2],"Images":["img.jpg"]}', CAST(N'2024-06-12T13:29:32.0633333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (40, N'Create new room', N'jelenaberber', N'{"Name":"fii","Capacity":2,"Size":10,"NumberOfUnits":5,"Price":5000.0,"Services":[1,2],"Images":null}', CAST(N'2024-06-12T13:49:57.9333333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (41, N'Create new room', N'jelenaberber', N'{"Name":"fii","Capacity":2,"Size":10,"NumberOfUnits":5,"Price":5000.0,"Services":[1,2],"Images":["552c5bfc-63b9-46f1-beb9-91d86fe5a99b.png"]}', CAST(N'2024-06-12T13:56:13.8100000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (42, N'Create new room', N'jelenaberber', N'{"Name":"fii","Capacity":2,"Size":10,"NumberOfUnits":5,"Price":5000.0,"Services":[1,2],"Images":["552c5bfc-63b9-46f1-beb9-91d86fe5a99b.png"]}', CAST(N'2024-06-12T13:56:20.4800000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (43, N'Create new room', N'jelenaberber', N'{"Name":"fii","Capacity":2,"Size":10,"NumberOfUnits":5,"Price":5000.0,"Services":[1,2],"Images":["552c5bfc-63b9-46f1-beb9-91d86fe5a99b.png"]}', CAST(N'2024-06-12T13:56:37.7233333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (44, N'Create new room', N'jelenaberber', N'{"Name":"fii","Capacity":2,"Size":10,"NumberOfUnits":5,"Price":5000.0,"Services":[1,2],"Images":["552c5bfc-63b9-46f1-beb9-91d86fe5a99b.png"]}', CAST(N'2024-06-12T13:58:43.2466667' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (45, N'Create new room', N'jelenaberber', N'{"Name":"fii","Capacity":2,"Size":10,"NumberOfUnits":5,"Price":5000.0,"Services":[1,2],"Images":["552c5bfc-63b9-46f1-beb9-91d86fe5a99b.png"]}', CAST(N'2024-06-12T14:00:55.5466667' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (46, N'Create new room', N'jelenaberber', N'{"Name":"fii","Capacity":2,"Size":10,"NumberOfUnits":5,"Price":5000.0,"Services":[1,2],"Images":["552c5bfc-63b9-46f1-beb9-91d86fe5a99b.png"]}', CAST(N'2024-06-12T14:05:38.4000000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (47, N'Create new room', N'jelenaberber', N'{"Name":"fii","Capacity":2,"Size":10,"NumberOfUnits":5,"Price":5000.0,"Services":[1,2],"Images":["552c5bfc-63b9-46f1-beb9-91d86fe5a99b.png"]}', CAST(N'2024-06-12T14:11:25.2000000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (48, N'Create new room', N'jelenaberber', N'{"Name":"fii","Capacity":2,"Size":10,"NumberOfUnits":5,"Price":5000.0,"Services":[1,2],"Images":["552c5bfc-63b9-46f1-beb9-91d86fe5a99b.png"]}', CAST(N'2024-06-12T14:13:05.1000000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (49, N'Create new room', N'jelenaberber', N'{"Name":"fii","Capacity":2,"Size":10,"NumberOfUnits":5,"Price":5000.0,"Services":[1,2],"Images":["552c5bfc-63b9-46f1-beb9-91d86fe5a99b.png"]}', CAST(N'2024-06-12T14:24:40.6666667' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (50, N'Create new room', N'jelenaberber', N'{"Name":"fii","Capacity":2,"Size":10,"NumberOfUnits":5,"Price":5000.0,"Services":[1,2],"Images":["552c5bfc-63b9-46f1-beb9-91d86fe5a99b.png"]}', CAST(N'2024-06-12T14:31:07.1533333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (51, N'Create new room', N'jelenaberber', N'{"Name":"fii","Capacity":2,"Size":10,"NumberOfUnits":5,"Price":5000.0,"Services":[1,2],"Images":["552c5bfc-63b9-46f1-beb9-91d86fe5a99b.png"]}', CAST(N'2024-06-12T14:31:42.2533333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (52, N'Create new room', N'jelenaberber', N'{"Name":"fii","Capacity":2,"Size":10,"NumberOfUnits":5,"Price":5000.0,"Services":[1,2],"Images":["552c5bfc-63b9-46f1-beb9-91d86fe5a99b.png"]}', CAST(N'2024-06-12T14:33:05.5733333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (53, N'Search Users', N'jelenaberber', N'{"Keyword":null,"MinPosts":null,"PerPage":10,"Page":1}', CAST(N'2024-06-12T16:50:26.8766667' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (54, N'Search Users', N'jelenaberber', N'{"Keyword":null,"MinPosts":null,"PerPage":10,"Page":1}', CAST(N'2024-06-12T16:52:38.9900000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (55, N'Search rooms', N'jelenaberber', N'{"Keyword":null,"PerPage":10,"Page":1}', CAST(N'2024-06-12T17:08:41.8433333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (56, N'Search rooms', N'jelenaberber', N'{"Keyword":null,"PerPage":10,"Page":1}', CAST(N'2024-06-12T17:09:23.2966667' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (57, N'Search rooms', N'jelenaberber', N'{"Keyword":null,"PerPage":10,"Page":1}', CAST(N'2024-06-12T17:09:34.8400000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (58, N'Search rooms', N'jelenaberber', N'{"Keyword":null,"PerPage":10,"Page":1}', CAST(N'2024-06-12T17:10:14.4133333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (59, N'Search rooms', N'jelenaberber', N'{"Keyword":null,"PerPage":10,"Page":1}', CAST(N'2024-06-12T17:10:28.1300000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (60, N'Search rooms', N'jelenaberber', N'{"Keyword":null,"PerPage":10,"Page":1}', CAST(N'2024-06-12T17:18:13.3066667' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (61, N'Search rooms', N'jelenaberber', N'{"Keyword":null,"PerPage":10,"Page":1}', CAST(N'2024-06-12T17:18:45.2100000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (62, N'Search rooms', N'jelenaberber', N'{"Keyword":"final","PerPage":10,"Page":1}', CAST(N'2024-06-12T17:19:14.6033333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (63, N'Search rooms', N'jelenaberber', N'{"Keyword":null,"PerPage":10,"Page":1}', CAST(N'2024-06-12T17:19:54.7966667' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (64, N'Search Users', N'jelenaberber', N'{"Keyword":null,"PerPage":10,"Page":1}', CAST(N'2024-06-12T17:21:02.8866667' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (65, N'Search Users', N'jelenaberber', N'{"Keyword":null,"PerPage":10,"Page":1}', CAST(N'2024-06-12T17:21:07.1166667' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (66, N'Search Users', N'jelenaberber', N'{"Keyword":null,"PerPage":10,"Page":1}', CAST(N'2024-06-12T17:21:09.2400000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (67, N'Search Users', N'jelenaberber', N'{"Keyword":null,"PerPage":10,"Page":1}', CAST(N'2024-06-12T17:21:11.6766667' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (68, N'Search rooms', N'jelenaberber', N'{"Keyword":null,"PerPage":10,"Page":1}', CAST(N'2024-06-12T17:23:31.0133333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (69, N'Search rooms', N'jelenaberber', N'{"Keyword":null,"PerPage":10,"Page":1}', CAST(N'2024-06-12T17:24:25.8100000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (70, N'Search rooms', N'jelenaberber', N'{"Keyword":"proba","PerPage":10,"Page":1}', CAST(N'2024-06-12T17:24:52.1233333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (71, N'Search rooms', N'jelenaberber', N'{"Keyword":"soba","PerPage":10,"Page":1}', CAST(N'2024-06-12T17:25:09.1200000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (72, N'Search Users', N'jelenaberber', N'{"Keyword":"soba","PerPage":10,"Page":1}', CAST(N'2024-06-12T17:25:28.6533333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (73, N'Search Users', N'jelenaberber', N'{"Keyword":"j","PerPage":10,"Page":1}', CAST(N'2024-06-12T17:25:33.2066667' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (74, N'Search Users', N'jelenaberber', N'{"Keyword":"b","PerPage":10,"Page":1}', CAST(N'2024-06-12T17:25:36.5266667' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (75, N'Search Users', N'jelenaberber', N'{"Keyword":"dd","PerPage":10,"Page":1}', CAST(N'2024-06-12T17:25:38.5100000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (76, N'Search rooms', N'jelenaberber', N'{"Keyword":null,"PerPage":10,"Page":1}', CAST(N'2024-06-13T12:01:33.2466667' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (77, N'Search rooms', N'jelenaberber', N'{"Keyword":"soba","PerPage":10,"Page":1}', CAST(N'2024-06-13T12:02:19.9800000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (78, N'Search Users', N'jelenaberber', N'{"Keyword":null,"PerPage":10,"Page":1}', CAST(N'2024-06-14T15:25:07.6433333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (79, N'Search Users', N'jelenaberber', N'{"Keyword":"k","PerPage":10,"Page":1}', CAST(N'2024-06-14T15:25:14.4633333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (80, N'Search Users', N'jelenaberber', N'{"Keyword":"je","PerPage":10,"Page":1}', CAST(N'2024-06-14T15:25:21.0500000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (81, N'Search Users', N'jelenaberber', N'{"Keyword":"be","PerPage":10,"Page":1}', CAST(N'2024-06-14T15:25:27.8166667' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (82, N'Search Users', N'jelenaberber', N'{"Keyword":"gm","PerPage":10,"Page":1}', CAST(N'2024-06-14T15:25:35.2733333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (83, N'Search Users', N'jelenaberber', N'{"Keyword":"č","PerPage":10,"Page":1}', CAST(N'2024-06-14T15:25:41.5766667' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (84, N'Create new room', N'jelenaberber', N'{"Name":"sobica","Capacity":5,"Size":55,"NumberOfUnits":null,"Price":10.0,"Services":null,"Images":null}', CAST(N'2024-06-14T15:35:37.1633333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (85, N'Create new room', N'jelenaberber', N'{"Name":"sobica","Capacity":5,"Size":55,"NumberOfUnits":5,"Price":10.0,"Services":null,"Images":["slika.jpg"]}', CAST(N'2024-06-14T15:36:28.3400000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (86, N'Update room', N'jelenaberber', N'{"Id":1,"Name":"sobica","Capacity":5,"Size":55,"NumberOfUnits":5,"Price":10.0,"Services":null,"Images":[""]}', CAST(N'2024-06-14T16:26:54.0100000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (87, N'Update room', N'jelenaberber', N'{"Id":1,"Name":"sobica","Capacity":5,"Size":55,"NumberOfUnits":5,"Price":10.0,"Services":[1,2],"Images":[""]}', CAST(N'2024-06-14T16:29:04.0600000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (88, N'Create restaurant service', N'jelenaberber', N'{"Name":"rucak","Description":"ovo je opis","PricePerDay":55.0}', CAST(N'2024-06-14T17:16:25.5700000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (89, N'Create restaurant service', N'jelenaberber', N'{"Name":"rucak","Description":"","PricePerDay":55.0}', CAST(N'2024-06-14T17:16:59.8900000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (90, N'Create restaurant service', N'jelenaberber', N'{"Name":"dorucak","Description":"","PricePerDay":55.0}', CAST(N'2024-06-14T17:18:31.8200000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (91, N'Update restaurant service', N'jelenaberber', N'{"Id":1,"Name":"dorucak","Description":"","PricePerDay":55.0}', CAST(N'2024-06-14T19:53:23.2933333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (92, N'Update restaurant service', N'jelenaberber', N'{"Id":1,"Name":"dorucak","Description":"ffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff","PricePerDay":55.0}', CAST(N'2024-06-14T19:54:02.1566667' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (93, N'Create service', N'jelenaberber', N'{"Name":"fen"}', CAST(N'2024-06-16T11:27:04.2733333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (94, N'Create service', N'jelenaberber', N'{"Name":"fen"}', CAST(N'2024-06-16T11:29:09.3833333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (95, N'Create service', N'jelenaberber', N'{"Name":"fen"}', CAST(N'2024-06-16T11:30:47.3266667' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (96, N'Create service', N'jelenaberber', N'{"Name":"fen"}', CAST(N'2024-06-16T11:31:50.6900000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (97, N'Create service', N'jelenaberber', N'{"Name":"fen"}', CAST(N'2024-06-16T11:34:07.4066667' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (98, N'Create service', N'jelenaberber', N'{"Name":"sampon"}', CAST(N'2024-06-16T11:34:45.5166667' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (99, N'Update room service', N'jelenaberber', N'{"Id":1,"Name":"Pogled"}', CAST(N'2024-06-16T11:35:29.0500000' AS DateTime2))
GO
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (100, N'Update room service', N'jelenaberber', N'{"Id":1,"Name":"sampon"}', CAST(N'2024-06-16T11:35:59.8433333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (101, N'Update room service', N'jelenaberber', N'{"Id":1,"Name":"Pogled"}', CAST(N'2024-06-16T11:36:13.7433333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (102, N'Create service', N'jelenaberber', N'{"Name":"Bazen"}', CAST(N'2024-06-16T12:02:57.6266667' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (103, N'Search rooms', N'jelenaberber', N'{"Keyword":null,"PerPage":10,"Page":1}', CAST(N'2024-06-16T12:28:00.6933333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (104, N'Search rooms', N'jelenaberber', N'{"Keyword":"s","PerPage":10,"Page":1}', CAST(N'2024-06-16T12:28:16.1600000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (105, N'Search rooms', N'jelenaberber', N'{"Keyword":null,"PerPage":10,"Page":1}', CAST(N'2024-06-16T12:28:25.2766667' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (106, N'Search Users', N'jelenaberber', N'{"Keyword":null,"PerPage":10,"Page":1}', CAST(N'2024-06-16T12:28:50.8000000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (107, N'Search Users', N'jelenaberber', N'{"Keyword":null,"PerPage":10,"Page":1}', CAST(N'2024-06-16T12:30:52.7100000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (108, N'Search room services', N'jelenaberber', N'{"Keyword":null,"PerPage":10,"Page":1}', CAST(N'2024-06-16T13:04:03.4500000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (109, N'Search room services', N'jelenaberber', N'{"Keyword":"b","PerPage":10,"Page":1}', CAST(N'2024-06-16T13:04:09.1166667' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (110, N'Search room services', N'jelenaberber', N'{"Keyword":"bazen","PerPage":10,"Page":1}', CAST(N'2024-06-16T13:04:16.9966667' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (111, N'Search room services', N'jelenaberber', N'{"Keyword":null,"PerPage":10,"Page":1}', CAST(N'2024-06-16T13:04:19.9166667' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (112, N'Search room services', N'jelenaberber', N'{"Keyword":"fen","PerPage":10,"Page":1}', CAST(N'2024-06-16T13:04:27.1933333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (113, N'Search room services', N'jelenaberber', N'{"Keyword":"fen","PerPage":10,"Page":1}', CAST(N'2024-06-16T13:04:50.4066667' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (114, N'Search room services', N'jelenaberber', N'{"Keyword":"fen","PerPage":10,"Page":1}', CAST(N'2024-06-16T13:05:20.7866667' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (115, N'Search room services', N'jelenaberber', N'{"Keyword":"fen","PerPage":10,"Page":1}', CAST(N'2024-06-16T13:06:00.6400000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (116, N'Search room services', N'jelenaberber', N'{"Keyword":"fen","PerPage":10,"Page":1}', CAST(N'2024-06-16T13:07:16.1600000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (117, N'Search room services', N'jelenaberber', N'{"Keyword":"sa","PerPage":10,"Page":1}', CAST(N'2024-06-16T13:07:16.1933333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (118, N'Search restaurant services', N'jelenaberber', N'{"Keyword":"sa","PerPage":10,"Page":1}', CAST(N'2024-06-16T13:08:27.1600000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (119, N'Search restaurant services', N'jelenaberber', N'{"Keyword":null,"PerPage":10,"Page":1}', CAST(N'2024-06-16T13:08:30.6200000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (120, N'Search restaurant services', N'jelenaberber', N'{"Keyword":"d","PerPage":10,"Page":1}', CAST(N'2024-06-16T13:08:35.1833333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (121, N'Search restaurant services', N'jelenaberber', N'{"Keyword":null,"PerPage":10,"Page":1}', CAST(N'2024-06-16T13:08:41.8933333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (122, N'Search restaurant services', N'jelenaberber', N'{"Keyword":null,"PerPage":10,"Page":1}', CAST(N'2024-06-16T13:10:19.6633333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (123, N'Search restaurant services', N'jelenaberber', N'{"Keyword":null,"PerPage":10,"Page":1}', CAST(N'2024-06-16T13:10:35.4733333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (124, N'Search rooms', N'jelenaberber', N'{"Keyword":null,"PerPage":10,"Page":1}', CAST(N'2024-06-17T13:43:36.7566667' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (125, N'Search rooms', N'jelenaberber', N'{"Keyword":"fi","PerPage":10,"Page":1}', CAST(N'2024-06-17T13:44:22.0733333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (126, N'Search rooms', N'jelenaberber', N'{"Keyword":"fi","PerPage":10,"Page":1}', CAST(N'2024-06-17T13:48:28.4200000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (127, N'Search rooms', N'jelenaberber', N'{"Keyword":"fi","PerPage":10,"Page":1}', CAST(N'2024-06-17T13:48:54.1766667' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (128, N'Get available rooms for searched dates', N'jelenaberber', N'{"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","NumberOfAdults":0,"NumberOfChildren":0,"PerPage":10,"Page":1}', CAST(N'2024-06-17T14:36:07.1766667' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (129, N'Get available rooms for searched dates', N'jelenaberber', N'{"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","NumberOfAdults":0,"NumberOfChildren":0,"PerPage":10,"Page":1}', CAST(N'2024-06-17T14:38:51.2900000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (130, N'Get available rooms for searched dates', N'jelenaberber', N'{"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","NumberOfAdults":0,"NumberOfChildren":0,"PerPage":10,"Page":1}', CAST(N'2024-06-17T14:39:15.0700000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (131, N'Get available rooms for searched dates', N'jelenaberber', N'{"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","NumberOfAdults":0,"NumberOfChildren":0,"PerPage":10,"Page":1}', CAST(N'2024-06-17T14:40:19.3366667' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (132, N'Get available rooms for searched dates', N'jelenaberber', N'{"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","NumberOfAdults":0,"NumberOfChildren":0,"PerPage":10,"Page":1}', CAST(N'2024-06-17T14:43:33.3033333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (133, N'Get available rooms for searched dates', N'jelenaberber', N'{"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","NumberOfAdults":0,"NumberOfChildren":0,"PerPage":10,"Page":1}', CAST(N'2024-06-17T14:44:47.9200000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (134, N'Get available rooms for searched dates', N'jelenaberber', N'{"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","NumberOfAdults":0,"NumberOfChildren":0,"PerPage":10,"Page":1}', CAST(N'2024-06-17T14:47:03.2900000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (135, N'Get available rooms for searched dates', N'jelenaberber', N'{"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","NumberOfAdults":0,"NumberOfChildren":0,"PerPage":10,"Page":1}', CAST(N'2024-06-17T14:47:06.6266667' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (136, N'Get available rooms for searched dates', N'jelenaberber', N'{"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","NumberOfAdults":2,"NumberOfChildren":0,"PerPage":10,"Page":1}', CAST(N'2024-06-17T15:01:32.0966667' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (137, N'Get available rooms for searched dates', N'jelenaberber', N'{"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","NumberOfAdults":2,"NumberOfChildren":0,"PerPage":10,"Page":1}', CAST(N'2024-06-17T15:02:21.1066667' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (138, N'Get available rooms for searched dates', N'jelenaberber', N'{"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","NumberOfAdults":2,"NumberOfChildren":0,"PerPage":10,"Page":1}', CAST(N'2024-06-17T15:02:22.2733333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (139, N'Get available rooms for searched dates', N'jelenaberber', N'{"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","NumberOfAdults":2,"NumberOfChildren":1,"PerPage":10,"Page":1}', CAST(N'2024-06-17T15:03:23.7233333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (140, N'Get available rooms for searched dates', N'jelenaberber', N'{"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","NumberOfAdults":2,"NumberOfChildren":1,"PerPage":10,"Page":1}', CAST(N'2024-06-17T15:03:24.9266667' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (141, N'Get available rooms for searched dates', N'jelenaberber', N'{"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","NumberOfAdults":2,"NumberOfChildren":1,"PerPage":10,"Page":1}', CAST(N'2024-06-17T15:05:15.7066667' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (142, N'Get available rooms for searched dates', N'jelenaberber', N'{"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","NumberOfAdults":2,"NumberOfChildren":1,"PerPage":10,"Page":1}', CAST(N'2024-06-17T15:05:17.2633333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (143, N'Get available rooms for searched dates', N'jelenaberber', N'{"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","NumberOfAdults":2,"NumberOfChildren":1,"PerPage":10,"Page":1}', CAST(N'2024-06-17T15:19:23.9133333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (144, N'Get available rooms for searched dates', N'jelenaberber', N'{"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","NumberOfAdults":2,"NumberOfChildren":1,"PerPage":10,"Page":1}', CAST(N'2024-06-17T15:19:27.8200000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (145, N'Get available rooms for searched dates', N'jelenaberber', N'{"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","NumberOfAdults":2,"NumberOfChildren":0,"PerPage":10,"Page":1}', CAST(N'2024-06-17T15:19:44.4200000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (146, N'Get available rooms for searched dates', N'jelenaberber', N'{"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","NumberOfAdults":2,"NumberOfChildren":0,"PerPage":10,"Page":1}', CAST(N'2024-06-17T15:19:47.7000000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (147, N'Get available rooms for searched dates', N'jelenaberber', N'{"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","NumberOfAdults":2,"NumberOfChildren":0,"PerPage":10,"Page":1}', CAST(N'2024-06-17T15:20:27.1600000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (148, N'Get available rooms for searched dates', N'jelenaberber', N'{"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","NumberOfAdults":2,"NumberOfChildren":0,"PerPage":10,"Page":1}', CAST(N'2024-06-17T15:20:27.1900000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (149, N'Get available rooms for searched dates', N'jelenaberber', N'{"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","NumberOfAdults":2,"NumberOfChildren":0,"PerPage":10,"Page":1}', CAST(N'2024-06-17T15:20:42.3600000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (150, N'Get available rooms for searched dates', N'jelenaberber', N'{"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","NumberOfAdults":2,"NumberOfChildren":0,"PerPage":10,"Page":1}', CAST(N'2024-06-17T15:20:42.5900000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (151, N'Get available rooms for searched dates', N'jelenaberber', N'{"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","NumberOfAdults":2,"NumberOfChildren":0,"PerPage":10,"Page":1}', CAST(N'2024-06-17T15:35:47.9366667' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (152, N'Get available rooms for searched dates', N'jelenaberber', N'{"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","NumberOfAdults":2,"NumberOfChildren":0,"PerPage":10,"Page":1}', CAST(N'2024-06-17T15:35:55.8600000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (153, N'Get available rooms for searched dates', N'jelenaberber', N'{"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","NumberOfAdults":2,"NumberOfChildren":0,"PerPage":10,"Page":1}', CAST(N'2024-06-17T15:36:11.7400000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (154, N'Get available rooms for searched dates', N'jelenaberber', N'{"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","NumberOfAdults":2,"NumberOfChildren":0,"PerPage":10,"Page":1}', CAST(N'2024-06-17T15:36:54.2100000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (155, N'Get available rooms for searched dates', N'jelenaberber', N'{"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","NumberOfAdults":2,"NumberOfChildren":0,"PerPage":10,"Page":1}', CAST(N'2024-06-17T15:37:21.4533333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (156, N'Get available rooms for searched dates', N'jelenaberber', N'{"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","NumberOfAdults":2,"NumberOfChildren":0,"PerPage":10,"Page":1}', CAST(N'2024-06-17T15:37:22.9266667' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (157, N'Get available rooms for searched dates', N'jelenaberber', N'{"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","NumberOfAdults":2,"NumberOfChildren":0,"PerPage":10,"Page":1}', CAST(N'2024-06-17T15:37:37.4100000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (158, N'Get available rooms for searched dates', N'jelenaberber', N'{"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","NumberOfAdults":2,"NumberOfChildren":0,"PerPage":10,"Page":1}', CAST(N'2024-06-17T15:42:30.4733333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (159, N'Get available rooms for searched dates', N'jelenaberber', N'{"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","NumberOfAdults":2,"NumberOfChildren":0,"PerPage":10,"Page":1}', CAST(N'2024-06-17T15:46:38.1433333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (160, N'Get available rooms for searched dates', N'jelenaberber', N'{"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","NumberOfAdults":2,"NumberOfChildren":0,"PerPage":10,"Page":1}', CAST(N'2024-06-17T15:47:25.6600000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (161, N'Get available rooms for searched dates', N'jelenaberber', N'{"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","NumberOfAdults":2,"NumberOfChildren":0,"PerPage":10,"Page":1}', CAST(N'2024-06-17T15:47:51.4200000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (162, N'Get available rooms for searched dates', N'jelenaberber', N'{"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","NumberOfAdults":2,"NumberOfChildren":0,"PerPage":10,"Page":1}', CAST(N'2024-06-17T15:47:51.4333333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (163, N'Get available rooms for searched dates', N'jelenaberber', N'{"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","NumberOfAdults":2,"NumberOfChildren":1,"PerPage":10,"Page":1}', CAST(N'2024-06-17T15:48:06.1000000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (164, N'Get available rooms for searched dates', N'jelenaberber', N'{"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","NumberOfAdults":2,"NumberOfChildren":1,"PerPage":10,"Page":1}', CAST(N'2024-06-17T15:48:06.1100000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (165, N'Get available rooms for searched dates', N'jelenaberber', N'{"CheckIn":"2024-07-30T00:00:00","CheckOut":"2024-08-06T00:00:00","NumberOfAdults":2,"NumberOfChildren":1,"PerPage":10,"Page":1}', CAST(N'2024-06-17T15:48:16.8200000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (166, N'Get available rooms for searched dates', N'jelenaberber', N'{"CheckIn":"2024-07-30T00:00:00","CheckOut":"2024-08-06T00:00:00","NumberOfAdults":2,"NumberOfChildren":1,"PerPage":10,"Page":1}', CAST(N'2024-06-17T15:48:16.8466667' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (167, N'Get available rooms for searched dates', N'jelenaberber', N'{"CheckIn":"2024-07-30T00:00:00","CheckOut":"2024-08-06T00:00:00","NumberOfAdults":2,"NumberOfChildren":1,"PerPage":10,"Page":1}', CAST(N'2024-06-17T15:49:39.0800000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (168, N'Get available rooms for searched dates', N'jelenaberber', N'{"CheckIn":"2024-07-30T00:00:00","CheckOut":"2024-08-06T00:00:00","NumberOfAdults":2,"NumberOfChildren":1,"PerPage":10,"Page":1}', CAST(N'2024-06-17T15:49:39.3400000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (169, N'Get available rooms for searched dates', N'jelenaberber', N'{"CheckIn":"2024-07-30T00:00:00","CheckOut":"2024-08-06T00:00:00","NumberOfAdults":0,"NumberOfChildren":-1,"PerPage":10,"Page":1}', CAST(N'2024-06-17T15:49:52.0333333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (170, N'Get available rooms for searched dates', N'jelenaberber', N'{"CheckIn":"2024-07-30T00:00:00","CheckOut":"2024-05-06T00:00:00","NumberOfAdults":0,"NumberOfChildren":0,"PerPage":10,"Page":1}', CAST(N'2024-06-17T15:50:01.2400000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (171, N'Get available rooms for searched dates', N'jelenaberber', N'{"CheckIn":"2024-03-30T00:00:00","CheckOut":"2024-05-06T00:00:00","NumberOfAdults":0,"NumberOfChildren":0,"PerPage":10,"Page":1}', CAST(N'2024-06-17T15:50:10.8433333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (172, N'Create booking', N'jelenaberber', N'{"TravelingForWork":false,"NumberOfAdults":0,"NumberOfChildren":0,"GuestName":null,"Request":null,"RestaurantServiceId":0,"CheckIn":"2024-03-30T00:00:00","CheckOut":"2024-05-06T00:00:00","FinalPrice":0.0,"Rooms":null}', CAST(N'2024-06-17T18:28:48.9733333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (173, N'Create booking', N'jelenaberber', N'{"TravelingForWork":false,"NumberOfAdults":0,"NumberOfChildren":0,"GuestName":null,"Request":null,"RestaurantServiceId":0,"CheckIn":"2024-03-30T00:00:00","CheckOut":"2024-05-06T00:00:00","FinalPrice":0.0,"Rooms":null}', CAST(N'2024-06-17T18:30:01.6533333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (174, N'Create booking', N'jelenaberber', N'{"TravelingForWork":false,"NumberOfAdults":0,"NumberOfChildren":0,"GuestName":null,"Request":null,"RestaurantServiceId":0,"CheckIn":"2024-03-30T00:00:00","CheckOut":"2024-05-06T00:00:00","FinalPrice":0.0,"Rooms":null}', CAST(N'2024-06-17T18:33:03.0500000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (175, N'Create booking', N'jelenaberber', N'{"TravelingForWork":false,"NumberOfAdults":1,"NumberOfChildren":0,"GuestName":"jelena berber","Request":null,"RestaurantServiceId":1,"CheckIn":"2024-03-30T00:00:00","CheckOut":"2024-05-06T00:00:00","FinalPrice":444.0,"Rooms":[{"RoomId":2,"quantity":1},{"RoomId":3,"quantity":2}]}', CAST(N'2024-06-17T19:11:33.1200000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (176, N'Create booking', N'jelenaberber', N'{"TravelingForWork":false,"NumberOfAdults":1,"NumberOfChildren":0,"GuestName":"jelena berber","Request":null,"RestaurantServiceId":1,"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","FinalPrice":444.0,"Rooms":[{"RoomId":2,"quantity":1},{"RoomId":3,"quantity":2}]}', CAST(N'2024-06-17T19:11:57.0233333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (177, N'Create booking', N'jelenaberber', N'{"TravelingForWork":false,"NumberOfAdults":1,"NumberOfChildren":0,"GuestName":"jelena berber","Request":null,"RestaurantServiceId":1,"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","FinalPrice":444.0,"Rooms":[{"RoomId":2,"quantity":1},{"RoomId":3,"quantity":2}]}', CAST(N'2024-06-17T19:12:07.5300000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (178, N'Create booking', N'jelenaberber', N'{"TravelingForWork":false,"NumberOfAdults":1,"NumberOfChildren":0,"GuestName":"jelena berber","Request":null,"RestaurantServiceId":1,"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","FinalPrice":444.0,"Rooms":[{"RoomId":2,"quantity":1},{"RoomId":3,"quantity":2}]}', CAST(N'2024-06-17T19:15:20.0200000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (179, N'Create booking', N'jelenaberber', N'{"TravelingForWork":false,"NumberOfAdults":1,"NumberOfChildren":0,"GuestName":"jelena berber","Request":null,"RestaurantServiceId":1,"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","FinalPrice":444.0,"Rooms":[{"RoomId":2,"quantity":1},{"RoomId":3,"quantity":2}]}', CAST(N'2024-06-17T19:22:26.6233333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (180, N'Update booking', N'jelenaberber', N'{"Id":2,"TravelingForWork":false,"NumberOfAdults":1,"NumberOfChildren":0,"GuestName":"jelena berber","Request":null,"RestaurantServiceId":1,"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","FinalPrice":444.0,"Rooms":[{"RoomId":2,"quantity":1},{"RoomId":2,"quantity":1}]}', CAST(N'2024-06-17T19:46:09.2400000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (181, N'Update booking', N'jelenaberber', N'{"Id":2,"TravelingForWork":false,"NumberOfAdults":1,"NumberOfChildren":0,"GuestName":"jelena berber","Request":null,"RestaurantServiceId":1,"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","FinalPrice":444.0,"Rooms":[{"RoomId":2,"quantity":1},{"RoomId":2,"quantity":1}]}', CAST(N'2024-06-17T19:46:41.0233333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (182, N'Update booking', N'jelenaberber', N'{"Id":2,"TravelingForWork":false,"NumberOfAdults":1,"NumberOfChildren":0,"GuestName":"jelena berber","Request":null,"RestaurantServiceId":1,"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","FinalPrice":444.0,"Rooms":[{"RoomId":2,"quantity":1},{"RoomId":2,"quantity":1}]}', CAST(N'2024-06-17T19:50:03.1133333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (183, N'Update booking', N'jelenaberber', N'{"Id":2,"TravelingForWork":false,"NumberOfAdults":1,"NumberOfChildren":0,"GuestName":"jelena berber","Request":null,"RestaurantServiceId":1,"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","FinalPrice":444.0,"Rooms":[{"RoomId":4,"quantity":1},{"RoomId":2,"quantity":1}]}', CAST(N'2024-06-17T19:51:52.1800000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (184, N'Create review', N'jelenaberber', N'{"RoomId":3,"Rate":1,"Comment":""}', CAST(N'2024-06-17T20:53:33.6066667' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (185, N'Create review', N'jelenaberber', N'{"RoomId":3,"Rate":1,"Comment":"yyyyyyyyyyyyyyyyyyy"}', CAST(N'2024-06-17T20:53:46.6000000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (186, N'Update review', N'jelenaberber', N'{"Id":1,"Rate":2,"Comment":"izmanjena recenzija"}', CAST(N'2024-06-18T10:13:47.6333333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (187, N'Search rooms', N'jelenaberber', N'{"Keyword":"fii","PerPage":10,"Page":1}', CAST(N'2024-06-18T10:42:32.3333333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (188, N'Search rooms', N'jelenaberber', N'{"Keyword":"fii","PerPage":10,"Page":1}', CAST(N'2024-06-18T10:47:50.5733333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (189, N'Get available rooms for searched dates', N'jelenaberber', N'{"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","NumberOfAdults":0,"NumberOfChildren":0,"PerPage":10,"Page":1}', CAST(N'2024-06-18T10:49:04.9000000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (190, N'Get available rooms for searched dates', N'jelenaberber', N'{"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","NumberOfAdults":0,"NumberOfChildren":0,"PerPage":10,"Page":1}', CAST(N'2024-06-18T10:49:05.0933333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (191, N'Search rooms', N'jelenaberber', N'{"Keyword":"fii","PerPage":10,"Page":1}', CAST(N'2024-06-18T10:52:14.2166667' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (192, N'Search rooms', N'jelenaberber', N'{"Keyword":"fii","PerPage":10,"Page":1}', CAST(N'2024-06-18T10:54:49.5033333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (193, N'Search rooms', N'jelenaberber', N'{"Keyword":"trec","PerPage":10,"Page":1}', CAST(N'2024-06-18T10:55:20.0900000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (194, N'Search rooms', N'jelenaberber', N'{"Keyword":"trec","PerPage":10,"Page":1}', CAST(N'2024-06-18T10:58:47.2200000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (195, N'Get bookings', N'jelenaberber', N'{"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","PerPage":10,"Page":1}', CAST(N'2024-06-18T12:28:18.0566667' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (196, N'Get bookings', N'jelenaberber', N'{"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","PerPage":10,"Page":1}', CAST(N'2024-06-18T12:29:18.3600000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (197, N'Get bookings', N'jelenaberber', N'{"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","PerPage":10,"Page":1}', CAST(N'2024-06-18T12:31:28.4133333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (198, N'Get bookings', N'jelenaberber', N'{"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","PerPage":10,"Page":1}', CAST(N'2024-06-18T12:32:36.4266667' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (199, N'Get bookings', N'jelenaberber', N'{"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","PerPage":10,"Page":1}', CAST(N'2024-06-18T12:32:46.4566667' AS DateTime2))
GO
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (200, N'Get bookings', N'jelenaberber', N'{"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","PerPage":10,"Page":1}', CAST(N'2024-06-18T12:36:52.1500000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (201, N'Get bookings', N'jelenaberber', N'{"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","PerPage":10,"Page":1}', CAST(N'2024-06-18T12:36:58.1900000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (202, N'Get bookings', N'jelenaberber', N'{"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","PerPage":10,"Page":1}', CAST(N'2024-06-18T12:37:08.1233333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (203, N'Get bookings', N'jelenaberber', N'{"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","PerPage":10,"Page":1}', CAST(N'2024-06-18T13:28:08.3700000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (204, N'Get bookings', N'jelenaberber', N'{"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","PerPage":10,"Page":1}', CAST(N'2024-06-18T13:33:11.0766667' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (205, N'Get bookings', N'jelenaberber', N'{"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","PerPage":10,"Page":1}', CAST(N'2024-06-18T13:37:09.0600000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (206, N'Get bookings', N'jelenaberber', N'{"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","PerPage":10,"Page":1}', CAST(N'2024-06-18T13:37:40.0566667' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (207, N'Get bookings', N'jelenaberber', N'{"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","PerPage":10,"Page":1}', CAST(N'2024-06-18T13:38:44.5566667' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (208, N'Get bookings', N'jelenaberber', N'{"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","PerPage":10,"Page":1}', CAST(N'2024-06-18T13:38:55.1300000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (209, N'Get bookings', N'jelenaberber', N'{"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","PerPage":10,"Page":1}', CAST(N'2024-06-18T13:40:52.1233333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (210, N'Get bookings', N'jelenaberber', N'{"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","PerPage":10,"Page":1}', CAST(N'2024-06-18T13:40:58.4100000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (211, N'Get bookings', N'jelenaberber', N'{"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","PerPage":10,"Page":1}', CAST(N'2024-06-18T13:41:43.0300000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (212, N'Get bookings', N'jelenaberber', N'{"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","PerPage":10,"Page":1}', CAST(N'2024-06-18T13:42:04.5500000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (213, N'Get bookings', N'jelenaberber', N'{"CheckIn":"2024-06-30T00:00:00","CheckOut":"2024-07-06T00:00:00","PerPage":10,"Page":1}', CAST(N'2024-06-18T13:42:13.9133333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (214, N'Update user', N'jelenaberber', N'{"Email":"fljkndslnls","Username":"userrr","FirstName":"ana","LastName":"lala","Password":"lozinka123"}', CAST(N'2024-06-18T14:40:27.8533333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (215, N'Update user', N'jelenaberber', N'{"Email":"fljkndslnls","Username":"userrr","FirstName":"ana","LastName":"lala","Password":"Lozinka123"}', CAST(N'2024-06-18T14:40:55.4166667' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (216, N'Update user access', N'userrr', N'{"UserId":3,"UseCaseIds":[1,2]}', CAST(N'2024-06-18T15:06:23.5600000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (217, N'Create booking', N'userrr', N'{"TravelingForWork":false,"NumberOfAdults":2,"NumberOfChildren":0,"GuestName":"jelena berber","Request":"","RestaurantServiceId":0,"CheckIn":"2024-06-24T00:00:00","CheckOut":"2024-07-24T00:00:00","FinalPrice":34455.0,"Rooms":null}', CAST(N'2024-06-18T16:28:46.3233333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (218, N'Create booking', N'userrr', N'{"TravelingForWork":false,"NumberOfAdults":2,"NumberOfChildren":0,"GuestName":"jelena berber","Request":"","RestaurantServiceId":1,"CheckIn":"2024-06-24T00:00:00","CheckOut":"2024-07-24T00:00:00","FinalPrice":34455.0,"Rooms":[{"RoomId":1,"quantity":1}]}', CAST(N'2024-06-18T16:29:46.4700000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (219, N'Create booking', N'userrr', N'{"TravelingForWork":false,"NumberOfAdults":2,"NumberOfChildren":0,"GuestName":"jelena berber","Request":"","RestaurantServiceId":1,"CheckIn":"2024-06-24T00:00:00","CheckOut":"2024-07-24T00:00:00","FinalPrice":34455.0,"Rooms":[{"RoomId":1,"quantity":1}]}', CAST(N'2024-06-18T16:30:08.2933333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (220, N'Create booking', N'userrr', N'{"TravelingForWork":false,"NumberOfAdults":2,"NumberOfChildren":0,"GuestName":"jelena berber","Request":"","RestaurantServiceId":1,"CheckIn":"2024-06-24T00:00:00","CheckOut":"2024-07-24T00:00:00","FinalPrice":34455.0,"Rooms":[{"RoomId":2,"quantity":1}]}', CAST(N'2024-06-18T16:30:54.6000000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (221, N'Create booking', N'userrr', N'{"TravelingForWork":false,"NumberOfAdults":2,"NumberOfChildren":0,"GuestName":"jelena berber","Request":"","RestaurantServiceId":2,"CheckIn":"2024-06-24T00:00:00","CheckOut":"2024-07-24T00:00:00","FinalPrice":34455.0,"Rooms":[{"RoomId":2,"quantity":1}]}', CAST(N'2024-06-18T16:34:31.3633333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (222, N'Create booking', N'userrr', N'{"TravelingForWork":false,"NumberOfAdults":2,"NumberOfChildren":0,"GuestName":"jelena berber","Request":"","RestaurantServiceId":2,"CheckIn":"2024-06-24T00:00:00","CheckOut":"2024-07-24T00:00:00","FinalPrice":34455.0,"Rooms":[{"RoomId":2,"quantity":1}]}', CAST(N'2024-06-18T16:35:00.7300000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (223, N'Create booking', N'userrr', N'{"TravelingForWork":false,"NumberOfAdults":2,"NumberOfChildren":0,"GuestName":"jelena berber","Request":"","RestaurantServiceId":2,"CheckIn":"2024-06-24T00:00:00","CheckOut":"2024-07-24T00:00:00","FinalPrice":34455.0,"Rooms":[{"RoomId":2,"quantity":1}]}', CAST(N'2024-06-18T16:35:10.6133333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (224, N'Update booking', N'userrr', N'{"Id":9,"TravelingForWork":false,"NumberOfAdults":2,"NumberOfChildren":0,"GuestName":"jelena berber","Request":"","RestaurantServiceId":2,"CheckIn":"2024-06-24T00:00:00","CheckOut":"2024-07-24T00:00:00","FinalPrice":34455.0,"Rooms":[{"RoomId":2,"quantity":1}]}', CAST(N'2024-06-18T16:36:59.2500000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (225, N'Create new room', N'userrr', N'{"Name":"Proba soba","Capacity":2,"Size":40,"NumberOfUnits":3,"Price":333.0,"Services":null,"Images":null}', CAST(N'2024-06-18T16:45:26.3600000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (226, N'Create new room', N'userrr', N'{"Name":"Proba soba","Capacity":2,"Size":40,"NumberOfUnits":3,"Price":333.0,"Services":null,"Images":["image1.png"]}', CAST(N'2024-06-18T16:46:52.0233333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (227, N'Create new room', N'userrr', N'{"Name":"Proba soba","Capacity":2,"Size":40,"NumberOfUnits":3,"Price":333.0,"Services":null,"Images":["image1.png"]}', CAST(N'2024-06-18T16:47:58.3566667' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (228, N'Create new room', N'userrr', N'{"Name":"Proba soba","Capacity":2,"Size":40,"NumberOfUnits":3,"Price":333.0,"Services":null,"Images":["image1.png"]}', CAST(N'2024-06-18T16:48:16.7800000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (229, N'Create new room', N'userrr', N'{"Name":"Proba soba","Capacity":2,"Size":40,"NumberOfUnits":3,"Price":333.0,"Services":null,"Images":["image1.png"]}', CAST(N'2024-06-18T16:48:36.2900000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (230, N'Create new room', N'userrr', N'{"Name":"Proba soba","Capacity":2,"Size":40,"NumberOfUnits":3,"Price":333.0,"Services":[2],"Images":["image1.png"]}', CAST(N'2024-06-18T16:49:29.2133333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (231, N'Create new room', N'userrr', N'{"Name":"ddd soba","Capacity":2,"Size":40,"NumberOfUnits":3,"Price":333.0,"Services":[2],"Images":["image1.png"]}', CAST(N'2024-06-18T16:49:46.6466667' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (232, N'Create new room', N'userrr', N'{"Name":"ddd soba","Capacity":2,"Size":40,"NumberOfUnits":5,"Price":333.0,"Services":[2],"Images":["image1.png"]}', CAST(N'2024-06-18T16:50:26.3700000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (233, N'Create new room', N'userrr', N'{"Name":"ered soba","Capacity":2,"Size":40,"NumberOfUnits":5,"Price":333.0,"Services":[2],"Images":["image1.png"]}', CAST(N'2024-06-18T16:50:33.3400000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (234, N'Create new room', N'userrr', N'{"Name":"ered soba","Capacity":2,"Size":40,"NumberOfUnits":5,"Price":333.0,"Services":[2],"Images":["image1.png"]}', CAST(N'2024-06-18T16:50:42.4533333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (235, N'Create new room', N'userrr', N'{"Name":" soba","Capacity":2,"Size":40,"NumberOfUnits":5,"Price":333.0,"Services":[5],"Images":["image1.png"]}', CAST(N'2024-06-18T16:51:01.3833333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (236, N'Search rooms', N'userrr', N'{"Keyword":null,"PerPage":10,"Page":1}', CAST(N'2024-06-18T17:06:24.7633333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (237, N'Get available rooms for searched dates', N'userrr', N'{"NumberOfAdults":0,"NumberOfChildren":0,"CheckIn":"2024-07-09T00:00:00","CheckOut":"2024-09-08T00:00:00","PerPage":10,"Page":1}', CAST(N'2024-06-18T17:07:57.3900000' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (238, N'Get available rooms for searched dates', N'userrr', N'{"NumberOfAdults":0,"NumberOfChildren":0,"CheckIn":"2024-07-09T00:00:00","CheckOut":"2024-09-08T00:00:00","PerPage":10,"Page":1}', CAST(N'2024-06-18T17:07:57.8066667' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (239, N'UserRegistration', N'userrr', N'{"Email":"jelenaber@gmail.com","Username":"jelena123","FirstName":"jelena","LastName":"berber","Password":"Lozinka1234"}', CAST(N'2024-06-18T17:09:55.0466667' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (240, N'UserRegistration', N'userrr', N'{"Email":"jelenaber@gmail.com","Username":"jelena123","FirstName":"jelena","LastName":"berber","Password":"Lozinka1234"}', CAST(N'2024-06-18T17:13:20.4233333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (241, N'UserRegistration', N'userrr', N'{"Email":"jelenaber123@gmail.com","Username":"jelena1234","FirstName":"jelena","LastName":"berber","Password":"Lozinka1234"}', CAST(N'2024-06-18T17:13:31.4433333' AS DateTime2))
INSERT [dbo].[UseCaseLogs] ([Id], [UseCaseName], [Username], [UseCaseData], [ExecutedAt]) VALUES (242, N'Update user', N'jelena1234', N'{"Email":"jelenaber123@gmail.com","Username":"jelena1234","FirstName":"jelena","LastName":"berber","Password":"Lozinka1234"}', CAST(N'2024-06-18T17:15:05.1333333' AS DateTime2))
SET IDENTITY_INSERT [dbo].[UseCaseLogs] OFF
GO
SET IDENTITY_INSERT [dbo].[Users] ON 

INSERT [dbo].[Users] ([Id], [Email], [Username], [FirstName], [LastName], [Password], [CreatedAt], [UpdatedAt], [IsActive]) VALUES (1, N'jelena.berber@gmail.com', N'userrr', N'ana', N'lala', N'$2a$10$ui9A6o12F0VdwK1YLWr8kucV6gY/Sv8dxJtq69eJwvUfIG4dZviSS', CAST(N'2024-06-07T12:38:52.3591143' AS DateTime2), CAST(N'2024-06-18T12:40:55.7732867' AS DateTime2), 1)
INSERT [dbo].[Users] ([Id], [Email], [Username], [FirstName], [LastName], [Password], [CreatedAt], [UpdatedAt], [IsActive]) VALUES (3, N'jelena@gmail.com', N'jeeeelena', N'Jelena', N'Berber', N'$2a$12$PTqkqaN9YiUB1x1dO3rLa.YjOn2oUz4lTOSMp4O2UXZYaK9u13AAa', CAST(N'2024-06-18T10:20:52.6400000' AS DateTime2), NULL, 1)
INSERT [dbo].[Users] ([Id], [Email], [Username], [FirstName], [LastName], [Password], [CreatedAt], [UpdatedAt], [IsActive]) VALUES (4, N'jelenaber@gmail.com', N'jelena123', N'jelena', N'berber', N'$2a$10$1YjAxVdIy15rQBdFc9ROBe6g6otFlzvw1MicMIdOkwSad9w5IFHxG', CAST(N'2024-06-18T15:09:55.5129550' AS DateTime2), NULL, 1)
INSERT [dbo].[Users] ([Id], [Email], [Username], [FirstName], [LastName], [Password], [CreatedAt], [UpdatedAt], [IsActive]) VALUES (5, N'jelenaber123@gmail.com', N'jelena1234', N'jelena', N'berber', N'$2a$10$.tsFL/hJljnFATsuscJbleTEZDYeZ4dzZgO0j26bgrrqqlVCapeAC', CAST(N'2024-06-18T15:13:31.9706650' AS DateTime2), CAST(N'2024-06-18T15:15:05.3890922' AS DateTime2), 1)
SET IDENTITY_INSERT [dbo].[Users] OFF
GO
INSERT [dbo].[UserUseCase] ([UserId], [UseCaseId]) VALUES (1, 2)
INSERT [dbo].[UserUseCase] ([UserId], [UseCaseId]) VALUES (1, 3)
INSERT [dbo].[UserUseCase] ([UserId], [UseCaseId]) VALUES (1, 4)
INSERT [dbo].[UserUseCase] ([UserId], [UseCaseId]) VALUES (1, 5)
INSERT [dbo].[UserUseCase] ([UserId], [UseCaseId]) VALUES (1, 6)
INSERT [dbo].[UserUseCase] ([UserId], [UseCaseId]) VALUES (1, 7)
INSERT [dbo].[UserUseCase] ([UserId], [UseCaseId]) VALUES (1, 8)
INSERT [dbo].[UserUseCase] ([UserId], [UseCaseId]) VALUES (1, 9)
INSERT [dbo].[UserUseCase] ([UserId], [UseCaseId]) VALUES (1, 10)
INSERT [dbo].[UserUseCase] ([UserId], [UseCaseId]) VALUES (1, 11)
INSERT [dbo].[UserUseCase] ([UserId], [UseCaseId]) VALUES (1, 12)
INSERT [dbo].[UserUseCase] ([UserId], [UseCaseId]) VALUES (1, 13)
INSERT [dbo].[UserUseCase] ([UserId], [UseCaseId]) VALUES (1, 14)
INSERT [dbo].[UserUseCase] ([UserId], [UseCaseId]) VALUES (1, 15)
INSERT [dbo].[UserUseCase] ([UserId], [UseCaseId]) VALUES (1, 16)
INSERT [dbo].[UserUseCase] ([UserId], [UseCaseId]) VALUES (1, 17)
INSERT [dbo].[UserUseCase] ([UserId], [UseCaseId]) VALUES (1, 18)
INSERT [dbo].[UserUseCase] ([UserId], [UseCaseId]) VALUES (3, 1)
INSERT [dbo].[UserUseCase] ([UserId], [UseCaseId]) VALUES (3, 2)
INSERT [dbo].[UserUseCase] ([UserId], [UseCaseId]) VALUES (4, 4)
INSERT [dbo].[UserUseCase] ([UserId], [UseCaseId]) VALUES (5, 4)
INSERT [dbo].[UserUseCase] ([UserId], [UseCaseId]) VALUES (5, 13)
INSERT [dbo].[UserUseCase] ([UserId], [UseCaseId]) VALUES (5, 15)
INSERT [dbo].[UserUseCase] ([UserId], [UseCaseId]) VALUES (5, 16)
INSERT [dbo].[UserUseCase] ([UserId], [UseCaseId]) VALUES (5, 17)
GO
/****** Object:  Index [IX_BookingRooms_BookingId]    Script Date: 18-Jun-24 18:34:05 ******/
CREATE NONCLUSTERED INDEX [IX_BookingRooms_BookingId] ON [dbo].[BookingRooms]
(
	[BookingId] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, SORT_IN_TEMPDB = OFF, DROP_EXISTING = OFF, ONLINE = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
GO
SET ANSI_PADDING ON
GO
/****** Object:  Index [IX_Bookings_GestName]    Script Date: 18-Jun-24 18:34:05 ******/
CREATE NONCLUSTERED INDEX [IX_Bookings_GestName] ON [dbo].[Bookings]
(
	[GestName] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, SORT_IN_TEMPDB = OFF, DROP_EXISTING = OFF, ONLINE = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
GO
/****** Object:  Index [IX_Bookings_RestaurantServiceId]    Script Date: 18-Jun-24 18:34:05 ******/
CREATE NONCLUSTERED INDEX [IX_Bookings_RestaurantServiceId] ON [dbo].[Bookings]
(
	[RestaurantServiceId] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, SORT_IN_TEMPDB = OFF, DROP_EXISTING = OFF, ONLINE = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
GO
/****** Object:  Index [IX_Bookings_UserId]    Script Date: 18-Jun-24 18:34:05 ******/
CREATE NONCLUSTERED INDEX [IX_Bookings_UserId] ON [dbo].[Bookings]
(
	[UserId] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, SORT_IN_TEMPDB = OFF, DROP_EXISTING = OFF, ONLINE = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
GO
SET ANSI_PADDING ON
GO
/****** Object:  Index [IX_RestaurantServices_Name]    Script Date: 18-Jun-24 18:34:05 ******/
CREATE UNIQUE NONCLUSTERED INDEX [IX_RestaurantServices_Name] ON [dbo].[RestaurantServices]
(
	[Name] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, SORT_IN_TEMPDB = OFF, IGNORE_DUP_KEY = OFF, DROP_EXISTING = OFF, ONLINE = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
GO
/****** Object:  Index [IX_Reviews_RoomId]    Script Date: 18-Jun-24 18:34:05 ******/
CREATE NONCLUSTERED INDEX [IX_Reviews_RoomId] ON [dbo].[Reviews]
(
	[RoomId] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, SORT_IN_TEMPDB = OFF, DROP_EXISTING = OFF, ONLINE = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
GO
/****** Object:  Index [IX_Reviews_UserId]    Script Date: 18-Jun-24 18:34:05 ******/
CREATE NONCLUSTERED INDEX [IX_Reviews_UserId] ON [dbo].[Reviews]
(
	[UserId] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, SORT_IN_TEMPDB = OFF, DROP_EXISTING = OFF, ONLINE = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
GO
/****** Object:  Index [IX_RoomImages_RoomId]    Script Date: 18-Jun-24 18:34:05 ******/
CREATE NONCLUSTERED INDEX [IX_RoomImages_RoomId] ON [dbo].[RoomImages]
(
	[RoomId] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, SORT_IN_TEMPDB = OFF, DROP_EXISTING = OFF, ONLINE = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
GO
/****** Object:  Index [IX_RoomServices_ServiceId]    Script Date: 18-Jun-24 18:34:05 ******/
CREATE NONCLUSTERED INDEX [IX_RoomServices_ServiceId] ON [dbo].[RoomServices]
(
	[ServiceId] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, SORT_IN_TEMPDB = OFF, DROP_EXISTING = OFF, ONLINE = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
GO
SET ANSI_PADDING ON
GO
/****** Object:  Index [IX_Services_Name]    Script Date: 18-Jun-24 18:34:05 ******/
CREATE NONCLUSTERED INDEX [IX_Services_Name] ON [dbo].[Services]
(
	[Name] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, SORT_IN_TEMPDB = OFF, DROP_EXISTING = OFF, ONLINE = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
GO
SET ANSI_PADDING ON
GO
/****** Object:  Index [IX_UseCaseLogs_Username_UseCaseName_ExecutedAt]    Script Date: 18-Jun-24 18:34:05 ******/
CREATE NONCLUSTERED INDEX [IX_UseCaseLogs_Username_UseCaseName_ExecutedAt] ON [dbo].[UseCaseLogs]
(
	[Username] ASC,
	[UseCaseName] ASC,
	[ExecutedAt] ASC
)
INCLUDE([UseCaseData]) WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, SORT_IN_TEMPDB = OFF, DROP_EXISTING = OFF, ONLINE = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
GO
SET ANSI_PADDING ON
GO
/****** Object:  Index [IX_Users_Email]    Script Date: 18-Jun-24 18:34:05 ******/
CREATE UNIQUE NONCLUSTERED INDEX [IX_Users_Email] ON [dbo].[Users]
(
	[Email] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, SORT_IN_TEMPDB = OFF, IGNORE_DUP_KEY = OFF, DROP_EXISTING = OFF, ONLINE = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
GO
SET ANSI_PADDING ON
GO
/****** Object:  Index [IX_Users_FirstName_LastName_Email_Username]    Script Date: 18-Jun-24 18:34:05 ******/
CREATE NONCLUSTERED INDEX [IX_Users_FirstName_LastName_Email_Username] ON [dbo].[Users]
(
	[FirstName] ASC,
	[LastName] ASC,
	[Email] ASC,
	[Username] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, SORT_IN_TEMPDB = OFF, DROP_EXISTING = OFF, ONLINE = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
GO
SET ANSI_PADDING ON
GO
/****** Object:  Index [IX_Users_Username]    Script Date: 18-Jun-24 18:34:05 ******/
CREATE UNIQUE NONCLUSTERED INDEX [IX_Users_Username] ON [dbo].[Users]
(
	[Username] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, SORT_IN_TEMPDB = OFF, IGNORE_DUP_KEY = OFF, DROP_EXISTING = OFF, ONLINE = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
GO
ALTER TABLE [dbo].[Bookings] ADD  DEFAULT (getdate()) FOR [CreatedAt]
GO
ALTER TABLE [dbo].[Bookings] ADD  DEFAULT (CONVERT([bit],(1))) FOR [IsActive]
GO
ALTER TABLE [dbo].[RestaurantServices] ADD  DEFAULT (getdate()) FOR [CreatedAt]
GO
ALTER TABLE [dbo].[RestaurantServices] ADD  DEFAULT (CONVERT([bit],(1))) FOR [IsActive]
GO
ALTER TABLE [dbo].[Reviews] ADD  DEFAULT (getdate()) FOR [CreatedAt]
GO
ALTER TABLE [dbo].[Reviews] ADD  DEFAULT (CONVERT([bit],(1))) FOR [IsActive]
GO
ALTER TABLE [dbo].[Rooms] ADD  DEFAULT (getdate()) FOR [CreatedAt]
GO
ALTER TABLE [dbo].[Rooms] ADD  DEFAULT (CONVERT([bit],(1))) FOR [IsActive]
GO
ALTER TABLE [dbo].[Services] ADD  DEFAULT ('0001-01-01T00:00:00.0000000') FOR [CreatedAt]
GO
ALTER TABLE [dbo].[Services] ADD  DEFAULT (CONVERT([bit],(0))) FOR [IsActive]
GO
ALTER TABLE [dbo].[UseCaseLogs] ADD  DEFAULT (getdate()) FOR [ExecutedAt]
GO
ALTER TABLE [dbo].[Users] ADD  DEFAULT (getdate()) FOR [CreatedAt]
GO
ALTER TABLE [dbo].[Users] ADD  DEFAULT (CONVERT([bit],(1))) FOR [IsActive]
GO
ALTER TABLE [dbo].[BookingRooms]  WITH CHECK ADD  CONSTRAINT [FK_BookingRooms_Bookings_BookingId] FOREIGN KEY([BookingId])
REFERENCES [dbo].[Bookings] ([Id])
ON DELETE CASCADE
GO
ALTER TABLE [dbo].[BookingRooms] CHECK CONSTRAINT [FK_BookingRooms_Bookings_BookingId]
GO
ALTER TABLE [dbo].[BookingRooms]  WITH CHECK ADD  CONSTRAINT [FK_BookingRooms_Rooms_RoomId] FOREIGN KEY([RoomId])
REFERENCES [dbo].[Rooms] ([Id])
ON DELETE CASCADE
GO
ALTER TABLE [dbo].[BookingRooms] CHECK CONSTRAINT [FK_BookingRooms_Rooms_RoomId]
GO
ALTER TABLE [dbo].[Bookings]  WITH CHECK ADD  CONSTRAINT [FK_Bookings_RestaurantServices_RestaurantServiceId] FOREIGN KEY([RestaurantServiceId])
REFERENCES [dbo].[RestaurantServices] ([Id])
GO
ALTER TABLE [dbo].[Bookings] CHECK CONSTRAINT [FK_Bookings_RestaurantServices_RestaurantServiceId]
GO
ALTER TABLE [dbo].[Bookings]  WITH CHECK ADD  CONSTRAINT [FK_Bookings_Users_UserId] FOREIGN KEY([UserId])
REFERENCES [dbo].[Users] ([Id])
GO
ALTER TABLE [dbo].[Bookings] CHECK CONSTRAINT [FK_Bookings_Users_UserId]
GO
ALTER TABLE [dbo].[Reviews]  WITH CHECK ADD  CONSTRAINT [FK_Reviews_Rooms_RoomId] FOREIGN KEY([RoomId])
REFERENCES [dbo].[Rooms] ([Id])
GO
ALTER TABLE [dbo].[Reviews] CHECK CONSTRAINT [FK_Reviews_Rooms_RoomId]
GO
ALTER TABLE [dbo].[Reviews]  WITH CHECK ADD  CONSTRAINT [FK_Reviews_Users_UserId] FOREIGN KEY([UserId])
REFERENCES [dbo].[Users] ([Id])
GO
ALTER TABLE [dbo].[Reviews] CHECK CONSTRAINT [FK_Reviews_Users_UserId]
GO
ALTER TABLE [dbo].[RoomImages]  WITH CHECK ADD  CONSTRAINT [FK_RoomImages_Rooms_RoomId] FOREIGN KEY([RoomId])
REFERENCES [dbo].[Rooms] ([Id])
GO
ALTER TABLE [dbo].[RoomImages] CHECK CONSTRAINT [FK_RoomImages_Rooms_RoomId]
GO
ALTER TABLE [dbo].[RoomServices]  WITH CHECK ADD  CONSTRAINT [FK_RoomServices_Rooms_RoomId] FOREIGN KEY([RoomId])
REFERENCES [dbo].[Rooms] ([Id])
ON DELETE CASCADE
GO
ALTER TABLE [dbo].[RoomServices] CHECK CONSTRAINT [FK_RoomServices_Rooms_RoomId]
GO
ALTER TABLE [dbo].[RoomServices]  WITH CHECK ADD  CONSTRAINT [FK_RoomServices_Services_ServiceId] FOREIGN KEY([ServiceId])
REFERENCES [dbo].[Services] ([Id])
ON DELETE CASCADE
GO
ALTER TABLE [dbo].[RoomServices] CHECK CONSTRAINT [FK_RoomServices_Services_ServiceId]
GO
ALTER TABLE [dbo].[UserUseCase]  WITH CHECK ADD  CONSTRAINT [FK_UserUseCase_Users_UserId] FOREIGN KEY([UserId])
REFERENCES [dbo].[Users] ([Id])
ON DELETE CASCADE
GO
ALTER TABLE [dbo].[UserUseCase] CHECK CONSTRAINT [FK_UserUseCase_Users_UserId]
GO
USE [master]
GO
ALTER DATABASE [Sona] SET  READ_WRITE 
GO
