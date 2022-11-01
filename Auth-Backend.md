# Notes on Auth

## Sources
- [freecodecamp nest.js guide](https://www.youtube.com/watch?v=GHTA143_b-s)
- [authentication docs](https://docs.nestjs.com/security/authentication)

## Info
_todo..._

## Implementation

### Setup (install packages & create files)
- CD into `server`
- Install packages
  - `npm i argon2`
    - hash passwords
  - `npm i @nestjs/jwt`
    - generates JWT token
  - `npm i class-validator`
    - allows for type validation on DTOs
  - `npm i passport-jwt`
    - allows for extracting JWT and creating PassportStrategy (specifically the JWT type)
  - `npm i @nestjs/passport`
    - nestjs wrapper for the passport framework; allows for extending `PassportStrategy`
- RUN `nest g module auth`
- RUN `nest g controller auth`
- RUN `nest g service auth`

## Implement classes for authentication

**`jwt.guard.ts`**
- guards determine whether a request should be handled by route handler (controller method) or not
  - protects (denies access) routes by requiring user to be signed in (authenticated) 
  - note: not sure how authorization by role would work atm
- we define our own custom guard by extending it from `AuthGuard` because it helps with providing better debug information
```ts
import { AuthGuard } from '@nestjs/passport';

export class JwtGuard extends AuthGuard('jwt') {}

// how to use guards: place @UseGuards(JwtGuard) on controller class or controller methods that need to be protected
```

**`auth.dto.ts`**
- Used to help extract and validate required user auth data from request body
```ts
import { IsEmail, IsNotEmpty, IsString } from 'class-validator';

export class AuthDto {
  @IsEmail()
  @IsNotEmpty()
  email: string;

  @IsString()
  @IsNotEmpty()
  password: string;
}

```

**`auth.service.ts`**
- Creates new user, hashes password, generates JWT token
```ts
import {
  ForbiddenException,
  Injectable,
} from '@nestjs/common';
import { AuthDto } from './dto/auth.dto';
import * as argon from 'argon2';
import { PrismaClientKnownRequestError } from '@prisma/client/runtime';
import { JwtService } from '@nestjs/jwt';
import { ConfigService } from '@nestjs/config';
import { PrismaService } from '../prisma/prisma.service';

@Injectable({})
export class AuthService {
  constructor(
    private prisma: PrismaService,
    private jwt: JwtService,
    private config: ConfigService,
  ) {}
  async signUp(dto: AuthDto) {
    try {
      // generate password hash
      const hash = await argon.hash(dto.password);

      // save new user in database
      const user = await this.prisma.user.create({
        data: {
          email: dto.email,
          hash,
        },
      });

      //delete user.hash;

      // return saved user
      return this.generateJWTToken(
        user.id,
        user.email,
      );
    } catch (err) {
      if (
        err instanceof
        PrismaClientKnownRequestError
      ) {
        if (err.code === 'P2002') {
          throw new ForbiddenException(
            'Credentials taken',
          );
        }
      }

      throw err;
    }
  }

  async signIn(dto: AuthDto) {
    // find the user by email
    const user =
      await this.prisma.user.findUnique({
        where: {
          email: dto.email,
        },
      });

    // if user does not exist throw exception
    if (!user)
      throw new ForbiddenException(
        'Credentials incorrect',
      );

    // compare password
    const pwMatches = await argon.verify(
      user.hash,
      dto.password,
    );
    // if password incorrect throw exception
    if (!pwMatches) {
      throw new ForbiddenException(
        'Credentials incorrect',
      );
    }

    // send back the user
    // delete user.hash;
    return this.generateJWTToken(
      user.id,
      user.email,
    );
  }

  async generateJWTToken(
    userId: number,
    email: string,
  ): Promise<{ access_token: string }> {
    const payload = {
      sub: userId,
      email,
    };

    const token = await this.jwt.signAsync(
      payload,
      {
        expiresIn: '15m',
        secret: this.config.get('JWT_SECRET'),
      },
    );

    return {
      access_token: token,
    };
  }
}
```

**`auth.controller.ts`**
- Used to handle API calls and invoke auth service operations
```ts
import { Body, Controller, HttpCode, HttpStatus, Post } from '@nestjs/common';
import { AuthService } from './auth.service';
import { AuthDto } from './dto/auth.dto';

@Controller('auth')
export class AuthController {
  constructor(private authService: AuthService) {}

  @Post('signup')
  signUp(@Body() dto: AuthDto) {
    return this.authService.signUp(dto);
  }

  @HttpCode(HttpStatus.OK)
  @Post('signin')
  signin(@Body() dto: AuthDto) {
    return this.authService.signIn(dto);
  }
}
```

**`jwt.strategy.ts`**
- Passport Strategies are used for 
  - (jwt) configuration: 
    - `jwtFromRequest`: supplies method by which the JWT will be extracted from `Request` (ex: headers, cookies, body, etc)
    - `secretOrKey`: used to sign the JWT token  (note: im not sure why we sign the token in `auth.service.ts` and also provide secret here for signing...maybe its used for decoding the JWT?)
  - validation:
    - Passport first verifies JWT's signature and decodes the payload
    - Then, `validate()` is invoked, passing the decoded payload as its single parameter
    - Finally, we return the payload as is required by PassportStrategy interface; this payload will be attached to `Request` as `user`
    - validation allows for placing further logic such as looking up `userId` in a list of revoked tokens and performing token revocation

```ts
import { Injectable } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import { PassportStrategy } from '@nestjs/passport';
import { ExtractJwt, Strategy } from 'passport-jwt';
import { PrismaService } from '../../prisma/prisma.service';

@Injectable()
export class JwtStrategy extends PassportStrategy(Strategy, 'jwt') {
  constructor(config: ConfigService, private prisma: PrismaService) {
    super({
      jwtFromRequest: ExtractJwt.fromAuthHeaderAsBearerToken(),
      secretOrKey: config.get('JWT_SECRET'),
    });
  }

  async validate(payload: { sub: number; email: string }) {
    const user = await this.prisma.user.findUnique({
      where: {
        id: payload.sub,
      },
    });

    delete user.hash;
    return user;
  }
}
```

